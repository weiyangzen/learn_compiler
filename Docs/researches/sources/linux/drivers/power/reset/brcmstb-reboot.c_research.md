# Research: sources/linux/drivers/power/reset/brcmstb-reboot.c

## Purpose
Provides Broadcom STB restart support, including reset-register mask handling and optional reset source configuration.

## Important APIs/Data Structures
Important data includes `struct reset_reg_mask` and the OF match table. Main functions are `brcmstb_restart_handler`, `brcmstb_reboot_probe`, and `brcmstb_reboot_init` registered with `subsys_initcall`.

## Control Flow
Probe locates memory-mapped reset registers from device-tree, reads match data or resources, and registers a managed restart handler. Restart writes the configured mask/value sequence and waits for reset.

## Dependencies
Depends on OF address/IRQ helpers, MMIO access, jiffies/delay handling, platform devices, and `devm_register_sys_off_handler`.

## Integration Points
Built by `POWER_RESET_BRCMSTB`; it integrates with Broadcom STB and BMIPS reboot paths as a sys-off restart handler.

## Risks
Register masks are SoC-specific and easy to misdescribe in DT. Reset write paths generally cannot recover if hardware does not reset. Initcall timing must make the handler available before normal reboot use.

## Test/Build Signals
Build with `ARCH_BRCMSTB`, `BMIPS_GENERIC`, or compile-test plus `MFD_SYSCON`. Test probe on supported compatibles and verify reboot register writes and timeout behavior.
