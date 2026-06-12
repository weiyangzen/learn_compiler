# Research: sources/linux/drivers/power/reset/rmobile-reset.c

## Purpose
Implements Renesas R-Mobile reset by writing a memory-mapped reset register from a sys-off restart handler.

## Important APIs/Data Structures
Important functions are `rmobile_reset_handler`, `rmobile_reset_probe`, OF match table `rmobile_reset_of_match`, and platform driver `rmobile_reset_driver`.

## Control Flow
Probe maps the reset resource from device-tree and registers a managed restart handler. Restart writes the reset command to the mapped register and delays/spins for reset.

## Dependencies
Depends on R-Mobile architecture or compile-test, OF address mapping, MMIO, platform devices, and sys-off restart handling.

## Integration Points
Selected by `POWER_RESET_RMOBILE`; it supplies the generic reboot path for Renesas R-Mobile SoCs.

## Risks
The driver assumes the mapped register is the correct reset control. If hardware does not reset, the callback returns only after a failed attempt. DT compatibility and resource order are critical.

## Test/Build Signals
Build with `ARCH_RMOBILE` or compile-test. Runtime tests should validate mapping, sys-off registration, and full board reset.
