# Smart Breadboard

A programmable breadboard platform for **software-controlled circuit prototyping and reconfiguration**.

The project uses an **MT8816 16×16 analog crosspoint switch** to create electrical connections between circuit nodes electronically. Instead of manually moving jumper wires whenever a circuit configuration changes, the goal is to allow connections to be created and modified directly through software.

> **Project status:** Work in progress

## Project Overview

Traditional breadboards are simple and effective for prototyping, but changing a circuit usually requires manually reconnecting jumper wires.

The Smart Breadboard explores a different approach by using an electronically controlled switching matrix to create and modify circuit connections programmatically.

The main goals of the project are to:

* Configure circuit connections through software
* Provide an Arduino-compatible control interface
* Develop a reusable library for controlling the switching hardware
* Automatically route requested electrical connections
* Reduce the amount of manual rewiring required during prototyping
* Investigate the practical limitations of programmable analog switching for breadboard-style applications

## Hardware

The current design is built around the **MT8816 analog crosspoint switch**.

The MT8816 provides a **16×16 switching matrix**, allowing programmable connections between its X and Y channels.

The main hardware components are:

* **MT8816** 16×16 analog crosspoint switch
* **MCP23017** I/O expander
* Arduino-compatible control interface
* Custom PCB
* Power and ground distribution
* External headers providing access to the switching-matrix channels

## System Architecture

A simplified representation of the current architecture is:

```text
                 ┌───────────────────────┐
                 │        Arduino        │
                 │                       │
                 │   Control Software    │
                 └───────────┬───────────┘
                             │
                             ▼
                 ┌───────────────────────┐
                 │       MCP23017        │
                 │      I/O Expander     │
                 └───────────┬───────────┘
                             │
                             ▼
              ┌──────────────────────────────┐
              │            MT8816            │
              │                              │
              │      16×16 Crosspoint        │
              │       Switching Matrix       │
              │                              │
              │   X0 ... X15 ↔ Y0 ... Y15    │
              └──────────────────────────────┘
```

The Arduino controls the switching hardware and selects the required crosspoints inside the MT8816 matrix, allowing electrical paths to be configured programmatically.

## PCB Design

A custom PCB was designed around the MT8816 switching matrix and Arduino-compatible control architecture.

The hardware development process included:

* System architecture development
* Schematic capture
* Component selection
* Component footprint selection and verification
* Power and ground distribution
* Signal routing
* Arduino interface design
* Design-for-manufacturing checks
* Bill of Materials preparation
* Pick-and-place and assembly file preparation

An important part of the project has been working through the practical constraints that appear between a schematic and a manufactured PCB. Component availability, footprints, assembly requirements, production files, and manufacturability have all influenced the final design.

## Firmware

The currently available software component is an Arduino library for controlling the MT8816:

[**MT8816 Arduino Library**](https://github.com/tarasfl/mt8816)

The library provides the low-level interface required to control individual crosspoints within the switching matrix.

Higher-level Smart Breadboard firmware and automatic routing functionality are still under development.

## Automatic Routing

A major future component of the project is an **automatic routing algorithm**.

Instead of requiring the user to manually specify individual MT8816 crosspoints, the goal is to allow connections to be requested at a higher level.

For example:

```text
Connect Node A to Node B
Connect Node C to Node D
```

The routing software would determine how the available switching resources should be configured to create the requested electrical connections.

This introduces several interesting engineering problems, including:

* Routing constraints
* Resource allocation
* Connection conflicts
* Switch availability
* Multiple simultaneous nets
* Detection of impossible routing configurations

The long-term goal is to move from direct crosspoint control toward a higher-level interface for configuring complete circuit connections.

## Roadmap

The next stages of development are:

1. Complete PCB bring-up
2. Verify power rails and control signals
3. Test individual MT8816 crosspoints
4. Test multiple simultaneous connections
5. Integrate the MT8816 library with the complete Smart Breadboard hardware
6. Characterize the electrical limitations of the switching matrix
7. Develop the automatic routing algorithm
8. Build demonstration circuits
9. Document test results, performance, and limitations
10. Demonstrate software-controlled circuit reconfiguration

## Testing

Planned hardware testing includes:

* Continuity testing
* Individual crosspoint verification
* Resistance measurements through active switches
* Multiple simultaneous connection tests
* Analog signal testing
* Digital signal testing
* Signal integrity evaluation
* Switching reliability testing
* Software-controlled reconfiguration tests

The electrical characteristics and practical limitations of the platform will be documented as testing progresses.

## Author

**Taras Fliorko**

Robotics Engineering student with interests in embedded systems, electronics, robotics, control systems, and hardware development.
