# Research: sources/linux/drivers/platform/x86/intel/bytcrc_pwrsrc.c

## Purpose
This driver reports Bay Trail Crystal Cove PMIC power-source, reset-source, and wake-source information. Optionally it registers a mains power-supply object for charger-presence notifications.

## Important APIs/Data Structures
`struct crc_pwrsrc_data` stores the PMIC regmap, debugfs root, optional `power_supply`, and latched reset/wake register values. Debugfs show helpers decode bitfields using string tables. `crc_pwrsrc_psy_desc` exposes `POWER_SUPPLY_PROP_ONLINE`.

## Control Flow
Probe reads and clears reset-source and wake-source registers immediately, optionally registers a power supply and IRQ handler when the parent property `linux,register-pwrsrc-power_supply` is set, then creates debugfs files `pwrsrc`, `resetsrc`, and `wakesrc`. The IRQ handler reads and clears the PMIC power-source IRQ register and calls `power_supply_changed()`.

## Dependencies
The file depends on an Intel SoC PMIC parent regmap, debugfs, platform devices, optional IRQ resource, power_supply core, and firmware/device properties.

## Integration Points
It binds as `crystal_cove_pwrsrc`, usually from an MFD child. Debugfs gives diagnostic state, and the optional power-supply object can feed charger/power-policy code.

## Risks
Wake-source clearing is behaviorally important: leaving the power-button wake bit set can turn reboot into poweroff on some tablets. The IRQ handler assumes the optional power supply exists when interrupts are requested. Debugfs output depends on latched values read at probe, not live reset/wake state.

## Test/Build Signals
Build requires `CONFIG_INTEL_BYTCRC_PWRSRC` and POWER_SUPPLY. Runtime checks include debugfs file creation, correct decoded wake/reset causes after boot, and online property updates when USB or DC source bits change.
