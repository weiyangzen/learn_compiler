# Research: sources/linux/drivers/net/ethernet/atheros/atl1c/atl1c_ethtool.c

## Purpose

`atl1c_ethtool.c` implements the `ethtool_ops` surface for the `atl1c` driver. It exposes link settings, register dumps, EEPROM reads, driver identity, Wake-on-LAN configuration, debug message level control, link renegotiation, and the final hook that installs those operations on a `net_device`.

The file is the user-visible configuration and diagnostics bridge from ethtool commands to `struct atl1c_adapter` and `struct atl1c_hw`.

## Important APIs/Data Structures

The main exported API is `atl1c_set_ethtool_ops(struct net_device *netdev)`, which assigns `netdev->ethtool_ops`.

Important static callbacks include:

- `atl1c_get_link_ksettings()` and `atl1c_set_link_ksettings()`: report and set port, speed, duplex, autonegotiation, supported link modes, and advertised modes.
- `atl1c_get_msglevel()` / `atl1c_set_msglevel()`: read and write `adapter->msg_enable`.
- `atl1c_get_regs_len()` / `atl1c_get_regs()`: return `AT_REGS_LEN` and fill an ethtool register dump from selected MAC/PCIe/PHY registers.
- `atl1c_get_eeprom_len()` / `atl1c_get_eeprom()`: report EEPROM size and read EEPROM bytes through `atl1c_read_eeprom()`.
- `atl1c_get_drvinfo()`: fill driver and bus strings.
- `atl1c_get_wol()` / `atl1c_set_wol()`: map ethtool WOL flags to `adapter->wol` using `AT_WUFC_MAG` and `AT_WUFC_LNKC`.
- `atl1c_nway_reset()`: calls `atl1c_reinit_locked()` when the interface is running.

The central data structures are `struct ethtool_link_ksettings`, `struct ethtool_regs`, `struct ethtool_eeprom`, `struct ethtool_drvinfo`, `struct ethtool_wolinfo`, `struct atl1c_adapter`, and `struct atl1c_hw`.

## Control Flow

For link settings, get flow reads cached link state from `adapter->link_speed` and `adapter->link_duplex`, combines base 10/100 support with optional gigabit support from `hw->link_cap_flags`, and converts legacy bitmaps to link-mode bitsets. Set flow serializes with `__AT_RESETTING`, computes a new `hw->autoneg_advertised` value from requested speed/duplex/autoneg, rejects 1000 half-duplex, and restarts autonegotiation via `atl1c_restart_autoneg()` if the advertised modes changed.

Register dump flow clears the caller buffer, sets dump version 1, reads a fixed set of MMIO registers via `AT_READ_REG`, then appends `MII_BMCR` and `MII_BMSR` PHY values into the final two u32 slots.

EEPROM flow rejects zero-length requests and devices without EEPROM, computes first and last dword from byte offset/length, allocates a temporary u32 buffer, reads aligned dwords with `atl1c_read_eeprom()`, copies the requested byte range, and frees the buffer.

WOL flow maps only magic-packet and PHY/link-change options into hardware flags. Unsupported ARP, secure magic, unicast, broadcast, and multicast WOL requests return `-EOPNOTSUPP`.

## Dependencies

The file depends on Linux netdevice, ethtool, and slab allocation APIs. It includes `atl1c.h`, which brings in adapter state, register constants, WOL flags, EEPROM length, and helper prototypes.

It calls hardware-layer functions from `atl1c_hw.c`: `atl1c_restart_autoneg()`, `atl1c_read_phy_reg()`, `atl1c_check_eeprom_exist()`, and `atl1c_read_eeprom()`. It also calls `atl1c_reinit_locked()` from `atl1c_main.c`.

## Integration Points

`atl1c_init_netdev()` in `atl1c_main.c` calls `atl1c_set_ethtool_ops()`, making these callbacks visible to userspace ethtool. Link settings integrate with the same autonegotiation fields used by PHY initialization. WOL settings integrate with suspend flow, where `adapter->wol` is passed to power-saving code. Register and EEPROM dumps integrate with hardware diagnostics by exposing selected MMIO/PHY/EEPROM state.

## Risks

The EEPROM read loop iterates `for (i = first_dword; i < last_dword; i++)`, which excludes `last_dword`; requests spanning exactly one dword or requiring the final dword may not populate all copied bytes. The function also has an unreachable second `return 0` after `return ret_val`.

`atl1c_set_link_ksettings()` accepts non-autoneg fixed modes by encoding a single advertised mode and calling autoneg restart rather than directly forcing BMCR. That may be intentional for this hardware but can surprise callers expecting forced mode semantics.

The reset serialization uses busy waiting on `__AT_RESETTING` with `msleep(1)`. If another path fails to clear the bit, ethtool setting can block indefinitely.

Register dump length and populated registers must remain consistent. `AT_REGS_LEN` is bytes, and the final two PHY slots assume enough room for `AT_REGS_LEN / sizeof(u32)` entries.

## Test/Build Signals

Build should verify that all callbacks match current `struct ethtool_ops` signatures and that legacy link mode conversion helpers are available. Runtime checks include `ethtool -i`, `ethtool -k`, `ethtool <dev>`, `ethtool -s` for supported modes, `ethtool -d` register dump length, `ethtool -e` EEPROM reads on EEPROM-backed hardware, and `ethtool -s wol g|p|d` behavior across suspend.
