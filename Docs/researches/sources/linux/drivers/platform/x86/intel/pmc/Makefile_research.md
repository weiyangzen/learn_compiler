# Research: sources/linux/drivers/platform/x86/intel/pmc/Makefile

## Purpose
This Makefile builds the Intel PMC core subsystem and SSRAM telemetry helper.

## Important APIs/Data Structures
`intel_pmc_core-y` aggregates common and platform-specific files including `core.o`, `spt.o`, `cnp.o`, `icl.o`, `tgl.o`, `adl.o`, `mtl.o`, `arl.o`, `lnl.o`, `ptl.o`, and `wcl.o`. `intel_pmc_core_pltdrv-y` contains `pltdrv.o`; `intel_pmc_ssram_telemetry-y` contains `ssram_telemetry.o`.

## Control Flow
Kbuild links the main PMC core and platform driver when `CONFIG_INTEL_PMC_CORE` is enabled, and links SSRAM telemetry when `CONFIG_INTEL_PMC_SSRAM_TELEMETRY` is enabled.

## Dependencies
The file depends on Kconfig selection and the platform-specific PMC files sharing declarations through `core.h`.

## Integration Points
`adl.c` contributes Alder Lake register maps to the main `intel_pmc_core` object. The platform driver object is built separately but under the same config.

## Risks
Adding a new Intel PMC generation requires adding its object to `intel_pmc_core-y`; otherwise device IDs in other files may reference missing maps. Link order must satisfy shared data definitions.

## Test/Build Signals
Successful builds should produce the main PMC core object with all listed generation maps and a separate platform driver object. Missing generation objects surface as unresolved references in core ID tables.
