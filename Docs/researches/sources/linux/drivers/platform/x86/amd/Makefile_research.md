# Research: sources/linux/drivers/platform/x86/amd/Makefile

## Purpose
This Makefile maps AMD platform/x86 Kconfig symbols to the object files and subdirectories compiled by kbuild.

## Important APIs/Data Structures
Important entries include `obj-$(CONFIG_AMD_3D_VCACHE) += amd_3d_vcache.o` with `amd_3d_vcache-y := x3d_vcache.o`, directory descent for `pmc/`, `hsmp/`, `pmf/`, and `hfi/`, plus direct objects `wbrf.o` and `amd_isp4.o`.

## Control Flow
kbuild evaluates each `obj-$()` assignment according to resolved Kconfig values. Composite object variables name the source members for generated module objects.

## Dependencies
It depends on symbols declared in `amd/Kconfig` and child Kconfig files. It also assumes matching source files and subdirectory Makefiles exist.

## Integration Points
The file connects configuration to modules named in help text, including `amd_isp4`, `amd-pmc`, `amd-pmf`, AMD HSMP variants, and AMD HFI.

## Risks
Symbol/object name drift will cause build failures or missing modules. Directory targets depend on child Makefiles to build the correct module names.

## Test/Build Signals
Build signals are `make M=drivers/platform/x86/amd` or full kernel builds under combinations of AMD platform symbols, especially allmodconfig and allyesconfig.
