# Research: sources/linux/drivers/net/ethernet/atheros/atl1c/atl1c_hw.c

## Purpose

`atl1c_hw.c` implements low-level hardware helper routines for the `atl1c` driver. It owns EEPROM/OTP access, MAC address programming and discovery, multicast hash programming, MDIO/PHY register access, PHY reset and initialization, autonegotiation setup, link status/speed detection, power-saving entry, Wake-on-LAN hardware setup, and post-link-change PHY tuning.

This file is the hardware abstraction layer used by `atl1c_main.c` and `atl1c_ethtool.c`; it does not register the PCI driver or handle packet rings directly.

## Important APIs/Data Structures

Public functions include:

- EEPROM/MAC helpers: `atl1c_check_eeprom_exist()`, `atl1c_hw_set_mac_addr()`, `atl1c_read_eeprom()`, `atl1c_read_mac_addr()`.
- Multicast helpers: `atl1c_hash_mc_addr()`, `atl1c_hash_set()`.
- MDIO/PHY access: `atl1c_wait_mdio_idle()`, `atl1c_stop_phy_polling()`, `atl1c_start_phy_polling()`, `atl1c_read_phy_core()`, `atl1c_write_phy_core()`, normal/ext/debug read-write wrappers.
- PHY/link operations: `atl1c_phy_disable()`, `atl1c_phy_reset()`, `atl1c_phy_init()`, `atl1c_get_link_status()`, `atl1c_get_speed_and_duplex()`, `atl1c_restart_autoneg()`, `atl1c_post_phy_linkchg()`.
- Suspend/WOL support: `atl1c_phy_to_ps_link()` and `atl1c_power_saving()`.

Private helpers include `atl1c_read_current_addr()`, `atl1c_get_permanent_address()`, and `atl1c_phy_setup_adv()`.

The main data structure is `struct atl1c_hw`; most functions also reach `hw->adapter`, `adapter->pdev`, and `adapter->link_speed/link_duplex` where logging, suspend state, or WOL programming needs adapter context.

## Control Flow

MAC address flow first tries the current station address, then, if EEPROM/OTP exists, enables OTP clock or adjusts L2C_B voltage as needed, triggers TWSI software load, waits for completion, restores voltage/clock state, and validates the station address. If no valid address is found, `atl1c_read_mac_addr()` generates a random permanent address and reports an error to the caller.

MDIO flow stops FPGA auto-polling if active, selects fast or slow MDIO clock depending on NIC type and hibernate state, optionally writes the extended MDIO address register, starts a read/write transaction, waits for idle, reads data for reads, then restarts polling.

PHY initialization flow resets GPHY through `REG_GPHY_CTRL`, applies revision/NIC-specific debug-port tuning, disables EEE by default for selected chips, writes standard debug defaults, enables link-change interrupts, reads PHY IDs, writes autoneg advertisement based on `hw->autoneg_advertised` and gigabit capability, and writes BMCR reset/autoneg settings.

Link detection reads BMSR twice for standard PHYs, or `REG_MT_SPEED` for `athr_mt`. Speed/duplex detection reads `MII_GIGA_PSSR` and maps resolved speed/duplex bits to Linux speed and `FULL_DUPLEX`/`HALF_DUPLEX`.

Power-saving flow optionally renegotiates to a lower-power link mode, composes MAC/GPHY/master/WOL register values, and either powers down without WOL or enables magic/link-change wake.

## Dependencies

The file depends on `atl1c.h`, which provides register constants from `atl1c_hw.h`, adapter/hw types, MMIO macros, WOL flags, and Linux networking state. It directly includes PCI, delay, MII, and CRC32 headers.

It relies on kernel helpers such as `ether_crc_le()`, `eth_random_addr()`, `is_valid_ether_addr()`, `msleep()`, `udelay()`, and netdev logging macros. Hardware dependencies include TWSI/OTP behavior, MDIO transaction semantics, PHY debug-port addresses, and NIC-type-specific workarounds.

## Integration Points

`atl1c_main.c` uses these functions during probe, reset, link-change work, open/close, suspend/resume, multicast updates, MII ioctls, and power management. `atl1c_ethtool.c` uses EEPROM, PHY, and autonegotiation helpers for userspace diagnostics and configuration.

The file integrates hardware state with adapter state through `hw->adapter`, especially for logging, WOL, and cached link speed/duplex. It also updates `hw->phy_configured`, `hw->mac_addr`, `hw->perm_mac_addr`, `hw->phy_id1`, and `hw->phy_id2`, which other driver layers rely on.

## Risks

EEPROM and OTP flows manipulate PHY voltage/debug registers on selected chips; early returns during timeout can skip restoration paths after voltage changes. MDIO operations return `-1` for timeout in several paths, which callers must treat as hardware failure.

The PHY reset sequence writes many magic debug values. These are highly hardware-specific and risky to modify without datasheet or hardware validation. EEE is explicitly disabled by default for some NICs; changing this may affect link stability.

Power-saving and WOL programming controls GPHY reset, IDDQ, hibernate, MAC RX enable, PCIe clock selection, and PHY interrupts. Bugs can cause failed resume, missed wake events, or link-down-on-suspend behavior.

For `athr_mt`, link status and speed use special MMIO registers and bypass standard PHY initialization, so generic PHY assumptions do not apply.

## Test/Build Signals

Build signals include successful resolution of helper prototypes declared in `atl1c_hw.h` and used by main/ethtool code. Runtime signals include valid MAC address discovery, reliable MDIO reads/writes, successful PHY ID reads, link up/down interrupts, correct speed/duplex reporting, multicast filtering, EEPROM dump success, suspend/resume, and WOL magic/link-change wake.

Hardware testing should cover L1C, L2C, L2C_B/B2, L1D, L1D_2, and MT paths because this file contains many NIC-type branches.
