# Research: sources/linux/arch/arm/mach-omap2/prm54xx.h

## Purpose
This header defines OMAP54xx PRM base/instance offsets and OMAP54xx-specific register offsets used by the shared OMAP4-style PRM backend.

## Important APIs/data structures
- `OMAP54XX_PRM_BASE` and `OMAP54XX_PRM_REGADDR()`.
- Instance macros for OCP socket, CKGEN, MPU, DSP, ABE, COREAON, CORE, IVA, CAM, DSS, GPU, L3INIT, WKUPAON, EMU, and DEVICE.
- OMAP54xx-specific voltage setup offsets such as `OMAP54XX_PRM_VOLTSETUP_CORE_RET_SLEEP_OFFSET` and related MPU/MM sleep-retention registers.

## Control flow
The file is declarative. OMAP5 init data in `prm_common.c` selects `omap44xx_prm_init()` plus `OMAP54XX_PRM_DEVICE_INST`, and callers use these macros for the actual OMAP54xx addressing layout.

## Dependencies
- Consumed by `prminst44xx.c`, `prm44xx.c`, and OMAP5 PM code.

## Integration points
- `prm_common.c` sets `device_inst_offset = OMAP54XX_PRM_DEVICE_INST` for OMAP5.
- Partition-aware register accessors can target OMAP54xx instances defined here.

## Risks
- OMAP54xx reuses the OMAP4 backend but not the exact register layout everywhere; callers must use this header rather than OMAP4430 constants.
- Address/offset mixups across OMAP4 vs OMAP5 can be subtle because instance names are similar.

## Test/build signals
- Compile-time inclusion by OMAP5-related PRM code.
- Runtime signal through correct device-instance selection and PRM register access on OMAP5 hardware.
