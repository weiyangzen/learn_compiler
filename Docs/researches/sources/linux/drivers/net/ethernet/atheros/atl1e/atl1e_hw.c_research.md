# Research: sources/linux/drivers/net/ethernet/atheros/atl1e/atl1e_hw.c

## Purpose

`atl1e_hw.c` implements low-level hardware helper routines for the `atl1e` driver. It manages EEPROM/VPD presence and reads, MAC address programming/discovery, multicast hash programming, MDIO PHY access, PCIe initialization, PHY autonegotiation setup, PHY reset/initialization, MAC/DMA reset, basic hardware initialization, speed/duplex detection, and autonegotiation restart.

It is the hardware-facing layer consumed by the driver lifecycle and ethtool code.

## Important APIs/Data Structures

Public functions include:

- EEPROM/MAC helpers: `atl1e_check_eeprom_exist()`, `atl1e_hw_set_mac_addr()`, `atl1e_write_eeprom()`, `atl1e_read_eeprom()`, `atl1e_read_mac_addr()`.
- Power/PHY helpers: `atl1e_force_ps()`, `atl1e_read_phy_reg()`, `atl1e_write_phy_reg()`, `atl1e_phy_commit()`, `atl1e_phy_init()`, `atl1e_restart_autoneg()`.
- Multicast helpers: `atl1e_hash_mc_addr()`, `atl1e_hash_set()`.
- Hardware lifecycle helpers: `atl1e_reset_hw()`, `atl1e_init_hw()`, and `atl1e_get_speed_and_duplex()`.

Private helpers are `atl1e_get_permanent_address()`, `atl1e_init_pcie()`, and `atl1e_phy_setup_autoneg_adv()`.

The central state is `struct atl1e_hw`, with access to `hw->adapter`, `hw->mac_addr`, `hw->perm_mac_addr`, `hw->media_type`, `hw->nic_type`, `hw->autoneg_advertised`, `hw->mii_autoneg_adv_reg`, `hw->mii_1000t_ctrl_reg`, `hw->phy_configured`, and `hw->re_autoneg`.

## Control Flow

EEPROM presence flow disables VPD mode if set in `REG_SPI_FLASH_CTRL`, reads `REG_PCIE_CAP_LIST`, and returns `0` when the capability value indicates EEPROM exists. This inverted convention is used by ethtool and MAC address discovery.

Permanent MAC discovery first trusts an already valid `hw->perm_mac_addr`. If EEPROM exists, it triggers TWSI software load and waits up to `AT_TWSI_EEPROM_TIMEOUT`. It then reads station address registers, byte-swaps into Ethernet order, validates the address, and copies it into `perm_mac_addr`. Failure returns an `AT_ERR_*` code. `atl1e_read_mac_addr()` copies permanent to current MAC or returns EEPROM error.

MDIO read/write flow builds a control word with register address, data for writes, read/write bit for reads, suppress-preamble bit, start bit, and clock select. It writes `REG_MDIO_CTRL`, waits with short delays until `MDIO_START|MDIO_BUSY` clears, and returns data or `AT_ERR_PHY`.

PHY initialization flow resets GPHY through `REG_GPHY_CTRL`, writes several debug-port tuning values, enables link-change interrupts, computes and writes autoneg advertisement registers, commits BMCR reset/autoneg restart, and marks `phy_configured`. If already configured, it only restarts autoneg when `re_autoneg` is set.

Hardware reset flow ensures PCI command bits for I/O, memory, and bus mastering are set, writes `MASTER_CTRL_SOFT_RST`, waits for `REG_IDLE_STATUS` to clear, and returns timeout on failure. `atl1e_init_hw()` initializes PCIe, clears multicast hash registers, and initializes PHY.

Speed/duplex flow reads `MII_AT001_PSSR`, requires resolved speed/duplex, maps 10/100/1000 bits to Linux speed values, and maps duplex bit to `FULL_DUPLEX` or `HALF_DUPLEX`.

## Dependencies

The file includes PCI, delay, MII, CRC32, and `atl1e.h`. It relies on `atl1e_hw.h` definitions included through `atl1e.h` for register offsets and bit constants.

Kernel dependencies include `ether_crc_le()`, `is_valid_ether_addr()`, MMIO accessors via macros, memory barriers, sleep/delay functions, PCI config access, and netdev logging.

## Integration Points

`atl1e_ethtool.c` uses EEPROM, PHY register, reset, and autoneg-related helpers. The build-linked but out-of-scope main driver is expected to call `atl1e_reset_hw()`, `atl1e_init_hw()`, `atl1e_phy_init()`, `atl1e_get_speed_and_duplex()`, `atl1e_hw_set_mac_addr()`, multicast hash helpers, and MAC read helpers during probe, open, link changes, and filtering updates.

The functions update shared `struct atl1e_hw` fields consumed by ethtool and main lifecycle code, including MAC addresses, advertisement registers, autoneg flags, and PHY configured state.

## Risks

The EEPROM existence return convention is inverted relative to many helper names and relative to `atl1c`: `0` means EEPROM exists. Misusing it can disable EEPROM access or reject valid devices.

`atl1e_write_eeprom()` is a stub that always returns `true`, so callers such as ethtool write can report success without actual persistence. This is a clear behavioral risk.

PHY initialization writes many magic debug-port values. These are hardware-specific and risky to change without hardware validation. The path also skips most work after `phy_configured` is true unless `re_autoneg` is set, so stale PHY state can persist across partial resets.

`atl1e_reset_hw()` depends on `REG_IDLE_STATUS` becoming zero within `AT_HW_MAX_IDLE_DELAY`; timeout handling logs and returns `AT_ERR_TIMEOUT`, which callers must handle by aborting bring-up.

## Test/Build Signals

Build signals include successful symbol resolution for helpers used by ethtool and main driver objects. Runtime signals include valid MAC address loading, MDIO read/write success, PHY initialization and link-change interrupt enablement, correct speed/duplex reporting, reset idle completion, multicast filtering, and `atl1e_init_hw()` success.

Specific tests should include EEPROM-present and EEPROM-absent devices, autonegotiation updates from ethtool, link flap handling, reset recovery, and verifying that EEPROM write behavior is either intentionally unsupported or fixed to reflect real hardware programming.
