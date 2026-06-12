# Research: sources/linux/security/loadpin/Makefile

## Purpose
This Makefile connects the LoadPin LSM object to the kernel build when `CONFIG_SECURITY_LOADPIN` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_SECURITY_LOADPIN) += loadpin.o` is the only build rule.

## Control Flow
There is no runtime control flow. The build system includes or omits `loadpin.o` according to the resolved Kconfig symbol.

## Dependencies
The rule depends on `SECURITY_LOADPIN` from `loadpin/Kconfig`. The actual source dependencies are in `loadpin.c`.

## Integration Points
The built object provides the `DEFINE_LSM(loadpin)` registration used by the LSM framework.

## Risks
The file is simple; the main risk is accidental build omission if the Kconfig symbol name changes without updating the Makefile.

## Test/Build Signals
With `CONFIG_SECURITY_LOADPIN=y`, `loadpin.o` should appear in the security build. With it unset, no LoadPin object should be linked.
