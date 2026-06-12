# Research: sources/linux/arch/arm/mach-omap2/prm33xx.h

## Purpose
This header defines AM33xx PRM instance offsets and key per-instance register offsets used by the AM33xx PRM backend and low-power code.

## Important APIs/data structures
- Instance offsets such as `AM33XX_PRM_OCP_SOCKET_INST`, `PER_INST`, `WKUP_INST`, `MPU_INST`, and `DEVICE_INST`.
- Register-offset groups for PER, WKUP, MPU, DEVICE, RTC, GFX, and CEFUSE PRM blocks.

## Control flow
Declarative only. `prm33xx.c` uses these offsets to locate hard-reset, power-state, and reset-control registers for each PRM instance.

## Dependencies
- Includes `prcm-common.h` and `prm.h`.
- Consumed by AM33xx PRM implementation and assembly PM code where needed.

## Integration points
- `am33xx_prm_global_sw_reset()` in `prm33xx.c` uses the device instance and reset-control offsets from here.
- Powerdomain descriptors for AM33xx must align with these PRM instance offsets.

## Risks
- The header exposes raw offsets only; incorrect pairing of instance and register offset would hit unrelated PRM blocks.
- AM33xx and AM43xx naming are similar but not interchangeable.

## Test/build signals
- Compile-time inclusion in `prm33xx.c`.
- Runtime signal through correct AM33xx PRM addressing and reset/power-state manipulation.
