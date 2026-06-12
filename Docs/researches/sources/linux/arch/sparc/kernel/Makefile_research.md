# Research: sources/linux/arch/sparc/kernel/Makefile

## Purpose
Defines which SPARC kernel objects are built for 32-bit versus 64-bit configurations and which optional features pull in additional subsystems.

## Important APIs/Data Structures
- `obj-y` and `obj-$(CONFIG_...)` assignments are the main data structure, mapping configuration symbols to object files.
- The file shows direct inclusion of many listed units, including `adi_64.o`, `central.o`, `cpumap.o`, `apc.o`, `auxio_$(BITS).o`, `btext.o`, `audit.o`, and `compat_audit.o`.

## Control Flow
Kbuild evaluates the configuration and expands the object lists into the final built-in archives for `arch/sparc/kernel`. Conditional blocks select architecture width, SMP, PM, audit, framebuffer, PCI, module, and compatibility support.

## Dependencies
Depends on the top-level Kbuild system and configuration symbols such as `CONFIG_SPARC64`, `CONFIG_SUN_PM`, `CONFIG_AUDIT`, `CONFIG_COMPAT`, `CONFIG_US3_MC`, and `CONFIG_SPARC64_SMP`.

## Integration Points
This is the build-time integration point for all listed SPARC kernel implementation files. It also exposes which features gate them, for example `cpumap.o` under `CONFIG_SPARC64_SMP` and `chmc.o` under `CONFIG_US3_MC`.

## Risks
Incorrect object selection causes missing features, duplicate functionality, or build breakage. Because many entries are conditional on width or platform, moving one file to the wrong guard can silently skew the supported architecture mix.

## Test/Build Signals
Primary build signal is whether Kbuild selects and links the intended objects under each configuration. There are no tests here beyond successful configuration-specific builds.
