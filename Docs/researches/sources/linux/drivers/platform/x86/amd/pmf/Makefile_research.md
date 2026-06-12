# Research: sources/linux/drivers/platform/x86/amd/pmf/Makefile

## Purpose
This Makefile builds the AMD PMF composite driver from the core, ACPI, static slider, Auto Mode, CnQF, TEE, and Smart PC capability files.

## Important APIs/Data Structures
The central Kbuild declarations are `obj-$(CONFIG_AMD_PMF) += amd-pmf.o` and `amd-pmf-y := core.o acpi.o sps.o auto-mode.o cnqf.o tee-if.o spc.o`.

## Control Flow
When `CONFIG_AMD_PMF` is enabled, Kbuild compiles every listed source into one composite driver. There are no per-feature object toggles inside this Makefile; feature gating happens at runtime through ACPI APMF capability bits and Kconfig debug conditionals.

## Dependencies
It depends on `AMD_PMF` from Kconfig and on all listed source files being present.

## Integration Points
The Makefile ties together the PMF register transport, ACPI firmware interface, platform profile/static slider control, dynamic policy engines, TEE policy execution, and Smart PC input collection.

## Risks
All runtime feature files are linked unconditionally with `AMD_PMF`, so unresolved symbols in any feature can break the whole driver even when a platform would not use that path.

## Test/Build Signals
Build with `CONFIG_AMD_PMF=m/y` and `CONFIG_AMD_PMF_DEBUG` enabled/disabled to confirm the composite object links and all feature files compile together.
