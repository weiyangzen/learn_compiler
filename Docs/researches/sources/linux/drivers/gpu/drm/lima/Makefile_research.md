# Research: sources/linux/drivers/gpu/drm/lima/Makefile

## Purpose
This Makefile defines the Lima DRM driver's composite object list.

## Important APIs/Data Structures
`lima-y` includes core driver, device, context, GEM, VM, scheduler, GP, PP, MMU, L2 cache, PMU, DLBU, bcast, devfreq, and trace objects. `obj-$(CONFIG_DRM_LIMA) += lima.o` links them under the Kconfig symbol.

## Control Flow
kbuild compiles each listed source into an object and links them into the composite `lima.o`, either built in or as a module.

## Dependencies
It depends on `CONFIG_DRM_LIMA` from Kconfig and on unlisted but required internal files such as `lima_sched.c`, `lima_vm.c`, `lima_regs.h`, and trace headers for the listed files to link.

## Integration Points
The listed source files provide the platform driver, render ioctl layer, memory management, hardware IP blocks, scheduling, power management, and tracepoints.

## Risks
Removing an object can create unresolved symbols or disable a required IP block path. Adding trace support in the composite means trace header generation must remain compatible with kbuild.

## Test/Build Signals
`make drivers/gpu/drm/lima/` with `CONFIG_DRM_LIMA` enabled should produce `lima.o` without unresolved references.
