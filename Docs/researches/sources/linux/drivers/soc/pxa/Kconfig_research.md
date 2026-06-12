# Research: sources/linux/drivers/soc/pxa/Kconfig

## Purpose
This Kconfig file declares minimal PXA platform support symbols for common PXA SoC helpers in this directory.

## Important APIs/Data Structures
`PLAT_PXA` is a bool platform marker. `PXA_SSP` is a tristate controlling generic PXA2xx SSP port support.

## Control Flow
The symbols do not present prompts except for help on `PXA_SSP`; other architecture Kconfig files are expected to select them. The sibling Makefile builds `ssp.o` under `PXA_SSP` and `mfp.o` under architecture symbols rather than `PLAT_PXA` directly.

## Dependencies
No dependencies are encoded in this small file. Actual usability depends on PXA or MMP architecture support, platform devices, clocks, and headers used by the C files.

## Integration Points
`PXA_SSP` enables the request/free APIs exported by `ssp.c`. `PLAT_PXA` is a shared platform marker for architecture configuration outside this listed subset.

## Risks
The symbols are intentionally low-level and can be selected by other config blocks; incorrect selection in a non-PXA build could expose build issues in dependent code. Since `PXA_SSP` has no explicit `depends on`, its selectors must ensure required platform context.

## Test/Build Signals
Config coverage should verify architecture Kconfigs select these symbols appropriately and that enabling `PXA_SSP` causes `ssp.o` to build.
