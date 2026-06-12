# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_of.h

## Purpose
Declares the LogiCVC OF property index enum, property descriptor structures, and parser helper prototypes.

## Important APIs/Data Structures
Defines `enum logicvc_of_property_index`, `struct logicvc_of_property_sv`, and `struct logicvc_of_property`. The enum covers display interface/colorspace/depth/row stride, optional dither/background/configurable flags, layers count, and per-layer depth/colorspace/alpha/offset/primary properties.

## Control Flow
No runtime control flow is present; implementations live in `logicvc_of.c`.

## Dependencies
Depends on basic C types supplied by includers. The prototypes use `struct device_node` without including OF headers in this file.

## Integration Points
Shared by the main DRM config parser and layer parser to refer to properties by index rather than string names.

## Risks
Adding enum entries requires updating the static property table in `logicvc_of.c`; otherwise parser indexes may be invalid or map to uninitialized descriptors.

## Test/Build Signals
Compile-time signal is consistent enum/table usage. Runtime signal is device-tree property parsing through the declared helpers.
