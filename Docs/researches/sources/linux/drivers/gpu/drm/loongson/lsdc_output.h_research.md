# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_output.h

## Purpose
Declares output initialization functions for LS7A1000 and LS7A2000 display pipes.

## Important APIs/Data Structures
Exposes `ls7a1000_output_init()` and `ls7a2000_output_init()`, each taking the DRM device, display pipe, optional DDC adapter, and pipe index.

## Control Flow
No runtime control flow is present in the header.

## Dependencies
Depends on central `lsdc_drv.h` for display pipe and DRM-related types.

## Integration Points
Referenced by chip descriptor KMS function tables and implemented by the two output variant source files.

## Risks
The LS7A2000 declaration names the first parameter `ldev` despite its type being `struct drm_device *`; this is harmless but can confuse readers.

## Test/Build Signals
Compile-time signal is output init callbacks resolving through descriptor tables. Runtime signal is connector/encoder creation by the declared functions.
