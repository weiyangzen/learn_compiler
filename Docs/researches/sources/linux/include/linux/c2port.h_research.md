# Research: sources/linux/include/linux/c2port.h

## Purpose
Declares the Silicon Labs C2 port device abstraction used by drivers to expose C2 debug/programming access and flash operations.

## Important APIs/Data Structures
`struct c2port_device` stores access state, flash access state, ID, name, operations, mutex, device pointer, and private data. `struct c2port_ops` supplies flash geometry and GPIO-like line operations for C2D and C2CK. Registration functions create and remove C2 port devices.

## Control Flow
A hardware driver registers a named device with line operations. The C2 core serializes access through the mutex and invokes callbacks to toggle access, direction, data, and clock lines.

## Dependencies
Forward declares `struct device`; uses `struct mutex` from surrounding kernel includes expected by consumers.

## Integration Points
Connects board-specific C2 line control with the C2 port core and device model.

## Risks
Callbacks directly manipulate hardware signal timing and direction; incorrect implementations can corrupt flash operations or bus state. The name is capped by `C2PORT_NAME_LEN`.

## Test/Build Signals
Build checks registration prototypes. Runtime signals include successful device registration, serialized reads/writes, flash geometry correctness, and unregister cleanup.
