# Research: sources/linux/drivers/power/reset/spacemit-p1-reboot.c

## Purpose
Implements SpacemiT P1 PMIC/MFD backed poweroff and restart handling.

## Important APIs/Data Structures
Important functions are `spacemit_p1_pwroff_handler`, `spacemit_p1_restart_handler`, `spacemit_p1_reboot_probe`, the platform ID table, and `spacemit_p1_reboot_driver`.

## Control Flow
Probe obtains the parent MFD/regmap context and registers both poweroff and restart handlers. The handlers set PMIC reboot/poweroff bits through regmap and wait for the hardware action.

## Dependencies
Depends on `MFD_SPACEMIT_P1`, regmap, platform-device IDs, and reboot/sys-off APIs.

## Integration Points
Selected by `POWER_RESET_SPACEMIT_P1`; it is the reset/poweroff child for SpacemiT P1 platform management hardware.

## Risks
The PMIC command bits are hardware ABI. Failed regmap updates late in shutdown leave the system alive. The Kconfig default follows the MFD symbol, so probe paths should tolerate being present whenever the MFD is enabled.

## Test/Build Signals
Build with `MFD_SPACEMIT_P1`. Tests should verify both restart and poweroff sys-off callbacks and inject regmap failures.
