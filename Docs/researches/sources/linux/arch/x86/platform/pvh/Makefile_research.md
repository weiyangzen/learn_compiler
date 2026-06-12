# Research: sources/linux/arch/x86/platform/pvh/Makefile

## Purpose
This Makefile configures the special build rules for PVH entry code and selects the PVH startup objects.

## Important APIs/Data Structures
- `OBJECT_FILES_NON_STANDARD_head.o := y` marks the assembly head object as non-standard.
- `KASAN_SANITIZE := n` disables KASAN instrumentation for this startup code.
- `obj-$(CONFIG_PVH) += enlighten.o` and `head.o` select the runtime and entry components.

## Control Flow
- Kbuild disables sanitizer assumptions for the PVH entry object and links the two PVH objects when `CONFIG_PVH` is enabled.

## Dependencies
- Depends on the PVH Kconfig symbol and x86 early boot infrastructure.

## Integration Points
- Build-time glue for the PVH boot/runtime path.

## Risks
- Startup code is intentionally special-cased; removing these build flags would likely break very early boot assumptions.

## Test/Build Signals
- Successful build with `CONFIG_PVH=y` is the main signal.
