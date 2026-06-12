# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/sysfs.c

## Purpose
This file exposes two administrative sysfs attributes for b43legacy devices: interference mitigation mode and short-preamble preference. It parses simple user input, checks capabilities, serializes with driver locks, and registers/unregisters the device files.

## Important APIs/Data Structures
The public API is `b43legacy_sysfs_register` and `b43legacy_sysfs_unregister`. Internal helpers are `get_integer`, `get_boolean`, show/store callbacks for `interference` and `shortpreamble`, and `DEVICE_ATTR` definitions. The code updates `wldev->phy.interfmode` through radio helpers and `wldev->short_preamble` directly.

## Control Flow
Registration requires the device to be initialized, creates `interference`, then creates `shortpreamble`, unwinding the first file if the second fails. Reads require `CAP_NET_ADMIN`, take `wl->mutex`, and format current state. Interference writes parse values 0-3, map them to b43legacy interference modes, lock both the driver mutex and IRQ spinlock, and call `b43legacy_radio_set_interference_mitigation`. Preamble writes parse boolean aliases and update `short_preamble` under the same lock pair. Unregistration removes both files.

## Dependencies
The file depends on Linux sysfs/device attributes, capability checks, b43legacy device conversion helpers, driver mutex/IRQ lock, PHY/radio mode constants, and `b43legacy_radio_set_interference_mitigation`.

## Integration Points
Main device setup/teardown calls the register/unregister functions. User space can tune legacy interference mitigation and short preamble through the created sysfs files. Radio and PHY layers consume the changed state.

## Risks
The attributes are writable only to `CAP_NET_ADMIN`, but they directly affect hardware state. The show path does not print the auto-WLAN mode even though the store path accepts value 3, so user-visible reporting may warn on that state. Lock ordering must remain consistent with the rest of the driver.

## Test/Build Signals
Build with sysfs and b43legacy. Runtime tests should verify file creation/removal, permission failures for unprivileged users, accepted boolean aliases, valid/invalid interference mode writes, error propagation for unsupported mitigation, and stable behavior during device stop/unregister.
