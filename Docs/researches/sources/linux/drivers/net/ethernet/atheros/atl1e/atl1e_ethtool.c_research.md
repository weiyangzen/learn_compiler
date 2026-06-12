# Research: sources/linux/drivers/net/ethernet/atheros/atl1e/atl1e_ethtool.c

## Purpose

`atl1e_ethtool.c` implements ethtool callbacks for the `atl1e` Ethernet driver. It exposes link settings, register dumps, EEPROM read/write access, driver identity, Wake-on-LAN settings, debug message level reporting, and nway reset support, then installs those callbacks on the netdevice.

This file is the userspace diagnostics/configuration bridge for the `atl1e` driver.

## Important APIs/Data Structures

The exported API is `atl1e_set_ethtool_ops(struct net_device *netdev)`, which assigns `netdev->ethtool_ops`.

Important callbacks include:

- `atl1e_get_link_ksettings()` and `atl1e_set_link_ksettings()`: report and update supported/advertised link modes.
- `atl1e_get_msglevel()`: returns `1` under `DBG`, otherwise `0`; unlike `atl1c`, there is no setter in this file.
- `atl1e_get_regs_len()` and `atl1e_get_regs()`: expose a fixed register dump of `AT_REGS_LEN * sizeof(u32)` bytes.
- `atl1e_get_eeprom_len()`, `atl1e_get_eeprom()`, and `atl1e_set_eeprom()`: expose EEPROM/VPD read and write operations.
- `atl1e_get_drvinfo()`: reports driver name, firmware version string `"L1e"`, and PCI bus name.
- `atl1e_get_wol()` and `atl1e_set_wol()`: map ethtool WOL options to `adapter->wol`.
- `atl1e_nway_reset()`: reinitializes a running device through `atl1e_reinit_locked()`.

Key data structures are `struct atl1e_adapter`, `struct atl1e_hw`, `struct ethtool_link_ksettings`, `struct ethtool_regs`, `struct ethtool_eeprom`, `struct ethtool_drvinfo`, and `struct ethtool_wolinfo`.

## Control Flow

Link-settings get flow builds supported modes from 10/100 TP/autoneg and optionally 1000 full for `athr_l1e`, combines TP/autoneg with `hw->autoneg_advertised`, reports cached link speed/duplex, and converts legacy bitmaps to ethtool link modes.

Set flow converts requested advertising modes to a legacy bitmap, serializes via `__AT_RESETTING`, requires autonegotiation, rejects gigabit modes on non-`athr_l1e` devices and rejects 1000 half-duplex, updates `hw->autoneg_advertised`, recomputes MII advertisement registers, marks `hw->re_autoneg`, then either cycles the running device with `atl1e_down()`/`atl1e_up()` or resets hardware if the netdev is down.

Register dump flow zeroes the buffer, encodes version from revision and device ID, reads a fixed list of PCIe/MAC/SRAM/WOL registers through `AT_READ_REG`, and stores `MII_BMCR`/`MII_BMSR` in slots 73 and 74.

EEPROM read flow computes dword bounds, reads aligned values with `atl1e_read_eeprom()`, then copies the requested byte range. EEPROM write flow validates magic, preserves partial first/last dwords via read-modify-write, copies caller bytes into a temporary buffer, and calls `atl1e_write_eeprom()`.

WOL flow supports magic-packet and PHY/link-change wake only; ARP, secure magic, unicast, multicast, and broadcast requests are rejected.

## Dependencies

The file depends on Linux netdevice, ethtool, and slab APIs, plus `atl1e.h`. It calls hardware helpers from `atl1e_hw.c`: `atl1e_check_eeprom_exist()`, `atl1e_read_eeprom()`, `atl1e_write_eeprom()`, `atl1e_read_phy_reg()`, and `atl1e_reset_hw()`.

It also calls lifecycle functions declared in `atl1e.h` but implemented outside this listed subset: `atl1e_down()`, `atl1e_up()`, and `atl1e_reinit_locked()`.

## Integration Points

The file integrates with userspace through `struct ethtool_ops`. It integrates with link management by modifying `hw->autoneg_advertised`, `hw->mii_autoneg_adv_reg`, `hw->mii_1000t_ctrl_reg`, and `hw->re_autoneg`, which the hardware layer and main lifecycle code consume.

EEPROM operations integrate with VPD access in `atl1e_hw.c`. WOL settings integrate with power-management code outside this listed file by updating `adapter->wol` and device wake enable state.

## Risks

The EEPROM existence logic is easy to misread because `atl1e_check_eeprom_exist()` returns `0` when EEPROM exists. This file follows that convention, but it is opposite of `atl1c`.

Both EEPROM read and write loops use dword range calculations where off-by-one errors are possible. The read loop iterates `i < last_dword`, excluding the final dword, which can leave requested bytes uninitialized for many ranges.

`atl1e_write_eeprom()` in the researched `atl1e_hw.c` returns `true` without programming hardware, so ethtool EEPROM writes appear successful but are a stub in this subset.

The link-setting path accepts only autonegotiation; forced speed/duplex requests return `-EINVAL`. It also uses `ADVERTISE_*` style values through ethtool conversion, so legacy bit compatibility is important.

## Test/Build Signals

Build signals include compatibility with current `struct ethtool_ops` and link-mode conversion APIs. Runtime tests should cover `ethtool -i`, link mode reporting, rejected forced mode, allowed autoneg advertising updates, `ethtool -d`, EEPROM read/write behavior, and WOL setting persistence across suspend.

Because lifecycle helpers are outside this work item, end-to-end link setting tests must include the full `atl1e` build.
