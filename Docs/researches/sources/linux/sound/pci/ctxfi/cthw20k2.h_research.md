# Research: sources/linux/sound/pci/ctxfi/cthw20k2.h

## Purpose
This header declares the constructor and destructor for the Creative 20k2 hardware object.

## Important APIs and Data Structures
It includes `cthardware.h` for `struct hw` and exposes `create_20k2_hw_obj(struct hw **rhw)` plus `destroy_20k2_hw_obj(struct hw *hw)`.

## Control Flow
The header itself has no runtime control flow. It provides the interface used by code that needs to instantiate or release the 20k2-specific `struct hw` implementation.

## Dependencies
The only direct dependency is `cthardware.h`. The implementation dependency is `cthw20k2.c`.

## Integration Points
The ATC/hardware selection layer uses these functions when a Creative 20k2 PCI ID is selected. The returned `struct hw` contains the vtable used by resource managers, mixer code, PCM paths, and timer code.

## Risks
The interface hides the concrete allocation type, so callers must release only through `destroy_20k2_hw_obj()`. Include ordering depends on `cthardware.h` defining the shared hardware contract.

## Test and Build Signals
Successful compilation confirms declarations match the implementation and callers. Runtime probe of a 20k2 card validates that object creation and destruction are wired correctly.
