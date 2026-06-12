# Research: sources/linux/arch/arm/mach-omap2/prcm_mpu44xx.h

## Purpose
This header defines the OMAP4430 PRCM_MPU base address, instance offsets, and per-instance register offsets for CPU0/CPU1 PRM and CM control.

## Important APIs/data structures
- `OMAP4430_PRCM_MPU_BASE` and `OMAP44XX_PRCM_MPU_REGADDR(inst, reg)` describe address formation.
- Instance macros include `OMAP4430_PRCM_MPU_OCP_SOCKET_PRCM_INST`, `DEVICE_PRM_INST`, `CPU0_INST`, and `CPU1_INST`.
- Register offset/address macros cover reset status, power-state control/status, context-loss, reset-control, and clock-control registers.

## Control flow
The header itself is declarative. Callers combine its offsets with the runtime-mapped base from `prcm_mpu44xx.c` or indirect helpers from `prminst44xx.c` to access CPU-specific PRCM MPU registers.

## Dependencies
- Includes `prcm_mpu_44xx_54xx.h` for shared extern declarations.
- Used by PRCM MPU access code and OMAP4 suspend/reset flows.

## Integration points
- `prcm_mpu44xx.c` uses the base macro during global initialization.
- Power-management code can reference CPU-specific offsets here when manipulating CPU clockdomain and reset state.

## Risks
- These are raw hardware offsets; mixing them with OMAP54xx or DRA7 definitions would target the wrong registers.
- The duplicated CPU0/CPU1 layout encourages copy-paste mistakes in callers.

## Test/build signals
- Compile-time use by OMAP4 PRCM MPU code.
- Runtime signal is correct CPU power-state and reset sequencing on OMAP4430-class systems.
