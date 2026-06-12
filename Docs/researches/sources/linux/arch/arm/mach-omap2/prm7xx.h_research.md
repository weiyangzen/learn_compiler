# Research: sources/linux/arch/arm/mach-omap2/prm7xx.h

## Purpose
This header defines DRA7xx PRM base addresses, instance offsets, and selected common register addresses for use by the shared OMAP4-style PRM backend and DRA7 PM code.

## Important APIs/data structures
- `DRA7XX_PRM_BASE` and `DRA7XX_PRM_REGADDR()`.
- Instance macros for MPU, DSP1/2, IPU, COREAON, CORE, IVA, CAM, DSS, GPU, L3INIT, L4PER, WKUPAON, EMU, EVE blocks, RTC, VPE, and DEVICE.
- Selected register addresses such as `DRA7XX_CM_CLKSEL_SYS`.

## Control flow
Declarative only. `prm_common.c` selects `DRA7XX_PRM_DEVICE_INST` in its init-data table, after which the OMAP4-style PRM backend uses DRA7-specific addresses defined here.

## Dependencies
- Included by `prminst44xx.c` and other DRA7-capable PRM code.

## Integration points
- `prm_common.c` uses `DRA7XX_PRM_DEVICE_INST` when creating the init data for DRA7.
- Shared PRM instance helpers consume the partition/instance layout described here.

## Risks
- DRA7 has a broader instance map than OMAP4/5, so using the wrong header can access a valid but unrelated block.
- The header mixes PRM instances and one CM address macro, which can blur subsystem boundaries.

## Test/build signals
- Compile-time inclusion in DRA7 PRM paths.
- Runtime signal through proper DRA7 PRM base/instance addressing.
