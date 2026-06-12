# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_factory_dce110.h

## Purpose
This header declares the DCE110 GPIO hardware factory initializer.

## Important APIs/Data Structures
It exposes `dal_hw_factory_dce110_init(struct hw_factory *factory)`. The `struct hw_factory` type is supplied by the common GPIO factory layer included by callers, not by this header.

## Control Flow
There is no runtime flow. Callers include this header and invoke the initializer to fill factory function pointers and pin-count metadata.

## Dependencies
The header relies on a visible declaration of `struct hw_factory` from the including context and uses only include guards to remain lightweight.

## Integration Points
ASIC-specific resource or GPIO setup code uses this declaration to select the DCE110 factory implementation built from `hw_factory_dce110.c`.

## Risks
Because `struct hw_factory` is not declared here, include order matters for strict compilers or static analyzers. Changing the initializer signature would affect all DCE110 factory users.

## Test/Build Signals
Compilation of DCE110 GPIO factory users validates include order and symbol visibility. Runtime validation occurs through the implementation's pin-count and callback initialization.
