# Research: sources/linux/drivers/power/reset/keystone-reset.c

## Purpose
Implements Texas Instruments Keystone restart through PLL/reset-controller syscon registers.

## Important APIs/Data Structures
Key state includes global `rspll_offset` and `pllctrl_regs`. Important functions are `rsctrl_enable_rspll_write`, `rsctrl_restart_handler`, `rsctrl_probe`, and the `rsctrl_driver` platform driver.

## Control Flow
Probe obtains syscon/regmap handles and register offsets, then registers a managed restart sys-off handler. The restart handler enables writes to the reset PLL control path and writes the reset sequence.

## Dependencies
Depends on TI Keystone architecture or compile-test, syscon/regmap, OF platform data, MMIO availability, and sys-off restart handling.

## Integration Points
Selected by `POWER_RESET_KEYSTONE`; it integrates Keystone reset control with the generic kernel restart path.

## Risks
The reset sequence is register-order sensitive. Missing syscon data or a failed write-enable step prevents reset. Global regmap/offset storage assumes a single reset controller.

## Test/Build Signals
Build with `ARCH_KEYSTONE` or compile-test and `MFD_SYSCON`. Tests should validate DT properties, regmap write sequences, sys-off registration, and full restart on hardware.
