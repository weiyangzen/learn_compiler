# Research: sources/linux/drivers/power/reset/linkstation-poweroff.c

## Purpose
Implements Buffalo LinkStation and related NAS poweroff behavior by programming external PHY registers and using a reboot notifier.

## Important APIs/Data Structures
Important data includes `struct power_off_cfg`, board-specific config entries, `linkstation_mvphy_reg_intn`, `readynas_mvphy_set_reg`, `linkstation_reboot_notifier`, and `linkstation_poweroff`. Module init/exit are `linkstation_poweroff_init` and `linkstation_poweroff_exit`.

## Control Flow
Initialization finds the matching OF node, locates the MDIO PHY, installs `pm_power_off` and a reboot notifier. Poweroff writes board-specific PHY register values to signal the microcontroller. The reboot notifier can restore or alter PHY state for restart paths.

## Dependencies
Depends on OF/MDIO, PHYLIB, platform OF helpers, module init/exit, reboot notifiers, and global `pm_power_off`.

## Integration Points
Selected by `POWER_RESET_LINKSTATION`; it bridges NAS board management logic through an Ethernet PHY side channel rather than direct SoC reset registers.

## Risks
PHY discovery and register definitions are board-specific. Global `pm_power_off` ownership can conflict with other poweroff providers. Incorrect PHY writes can affect networking or fail to notify the board controller.

## Test/Build Signals
Build with `OF_MDIO` and `PHYLIB`. Runtime tests should verify matched board config, MDIO writes during poweroff, reboot notifier behavior, and safe module removal restoring hooks.
