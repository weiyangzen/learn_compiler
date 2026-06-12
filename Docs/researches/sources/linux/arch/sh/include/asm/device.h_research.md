# Research: sources/linux/arch/sh/include/asm/device.h

## Purpose
Defines SH-specific additions to `struct device`, mainly DMA-related state embedded in the architecture device wrapper.

## Important APIs/Data Structures
- Primary callable routines include `plat_early_device_setup`, `platform_resource_setup_memory`.
- Important macros and constants include `__ASM_SH_DEVICE_H`.
- Direct include dependencies visible in the file are `<asm-generic/device.h>`.

## Control Flow
- The file's executable flow is concentrated in `plat_early_device_setup`, `platform_resource_setup_memory`, which are the main entry points other SH code reaches.
- Accessor calls are usually inlined into drivers or platform code, so ordering, aliasing, and accessor width are all decided by this header's definitions.

## Dependencies
- Direct include dependencies are `<asm-generic/device.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Platform setup and drivers consume these I/O abstractions to reach SH memory-mapped or trapped devices with the right ordering.

## Risks
- I/O accessor mismatches can reorder or mis-size device transactions and are hard to validate without target hardware.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `plat_early_device_setup`, `platform_resource_setup_memory`.
- Driver probe and device I/O on the corresponding SH platform are the practical validation path for these accessors or register definitions.
- File shape signal: this header is 17 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
