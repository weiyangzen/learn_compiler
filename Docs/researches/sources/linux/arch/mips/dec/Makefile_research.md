# Research: sources/linux/arch/mips/dec/Makefile

## Purpose
- Declares the DECstation/DECsystem architecture object set and conditionally adds TURBOchannel and write-buffer-flush support.

## Important APIs and Data Structures
- Uses `obj-y`, `obj-$(CONFIG_TC)`, and `obj-$(CONFIG_CPU_HAS_WB)` to control compilation.

## Control Flow
- Always builds bus-error, interrupt, platform, reset, setup, and time support.
- Adds `tc.o` only when TURBOchannel is enabled and `wbflush.o` only for CPUs with the write-buffer feature flag.

## Dependencies
- Depends on Kbuild and the listed source files.

## Integration Points
- Defines the linked code boundary for DEC machine support.

## Risks
- Incorrect config gating would either omit required machine support or link dead code for unsupported hardware.

## Test/Build Signals
- Build signal is the expected object list for a given DEC kernel configuration.
