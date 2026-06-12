# Research: sources/linux/drivers/usb/phy/phy-am335x-control.c

## Purpose
This file implements the AM335x USB control-module driver that owns shared PHY power and wakeup registers. It exposes a small `phy_control` callback table used by the AM335x USB PHY driver.

## Important APIs/Data Structures
`struct am335x_control_usb` stores the device, mapped `phy_reg` and `wkup` register blocks, a spinlock, and embedded `struct phy_control`. The exported API is `am335x_get_phy_control(struct device *dev)`. Internal callbacks are `am335x_phy_power()` and `am335x_phy_wkup()`.

## Control Flow
Probe matches `ti,am335x-usb-ctrl-module`, maps named resources `phy_ctrl` and `wakeup`, initializes the lock, copies the matched callback table, and stores driver data. `am335x_get_phy_control()` parses a consumer device's `ti,ctrl_mod` phandle, finds the matching platform device, and returns its embedded control object. Power operations choose USB0 or USB1 register offsets, set or clear power-down bits, and configure VBUS/session comparators by role. Wakeup operations update the wake-enable register under spinlock.

## Dependencies
The file depends on OF phandles, platform bus lookup, MMIO register access, spinlocks, and `phy-am335x-control.h`.

## Integration Points
`phy-am335x.c` calls `am335x_get_phy_control()` and then invokes `phy_ctrl_power()` and `phy_ctrl_wkup()`. Kconfig selects this hidden driver when `AM335X_PHY_USB` is enabled.

## Risks
Invalid PHY IDs trigger `WARN_ON()` and no register update. `am335x_get_phy_control()` depends on the control module having already probed; otherwise consumers defer. Power sequencing relies on a fixed 1 ms delay after enabling.

## Test/Build Signals
Build signal is `CONFIG_AM335X_CONTROL_USB`. Runtime validation includes successful mapping of named resources, phandle resolution, AM335x PHY probe no longer deferring, and correct suspend/resume wake behavior.
