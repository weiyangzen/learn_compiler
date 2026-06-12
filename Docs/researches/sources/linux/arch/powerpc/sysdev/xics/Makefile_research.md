# Research: sources/linux/arch/powerpc/sysdev/xics/Makefile

## Purpose
Defines which XICS implementation objects are always built and which are conditional on backend configuration symbols.

## Important APIs/Data Structures
The key build mappings are unconditional `xics-common.o`, conditional `icp-native.o`, `icp-hv.o`, `ics-rtas.o`, `ics-native.o`, and the OPAL pair `ics-opal.o icp-opal.o` under `CONFIG_PPC_POWERNV`. There are no runtime data structures.

## Control Flow
Kbuild uses these rules to compose the XICS subsystem: common logic is always linked when the directory participates, while backend objects appear only when the corresponding config symbols are set.

## Dependencies
Depends on the XICS Kconfig symbols and on PowerNV support for the OPAL-backed pair.

## Integration Points
This Makefile is the build-time connection between configuration and the init fallback order in `xics-common.c`.

## Risks
If backend selection symbols change without matching Makefile updates, runtime initialization can fail because `xics-common.c` probes for backends that were never compiled in.

## Test/Build Signals
The main signal is the generated object list for a given configuration. There are no runtime tests in the file itself.
