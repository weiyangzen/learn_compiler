# Research: sources/linux/drivers/platform/x86/amd/pmc/Makefile

## Purpose
This Makefile builds the AMD PMC composite driver object and optional MP2 STB support.

## Important APIs/Data Structures
The key Kbuild declarations are `obj-$(CONFIG_AMD_PMC) += amd-pmc.o`, `amd-pmc-y := pmc.o pmc-quirks.o mp1_stb.o`, and `amd-pmc-$(CONFIG_AMD_MP2_STB) += mp2_stb.o`.

## Control Flow
Kbuild always includes the core PMC file, quirk file, and MP1 STB file when `CONFIG_AMD_PMC` is set. MP2 STB support is conditionally included in the same composite object.

## Dependencies
The file depends on symbols from `pmc/Kconfig` and the listed C sources in the same directory.

## Integration Points
It ties S2Idle PMC logic, platform quirks, MP1 STB, and optional MP2 STB into the single `amd-pmc` module or built-in object.

## Risks
Because MP2 STB is linked into the PMC object, symbol visibility and initialization order are local to the composite driver. Missing a source from `amd-pmc-y` would leave declared helpers unresolved.

## Test/Build Signals
Build `CONFIG_AMD_PMC=m/y` with `CONFIG_AMD_MP2_STB` both enabled and disabled. Confirm the resulting object includes MP2 debugfs functions only in the enabled case.
