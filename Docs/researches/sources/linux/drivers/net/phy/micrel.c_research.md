# Research: sources/linux/drivers/net/phy/micrel.c

## Purpose

`micrel.c` is the main Micrel/Microchip KSZ and LAN PHY driver. It supports many 10/100, gigabit, switch-integrated, and PTP-capable PHY variants, including KSZ80xx, KSZ88xx/87xx switches, KSZ9021/9031/9131, KSZ9477, LAN8804, LAN8814, LAN8841, LAN8842, and LAN9645X. The file combines common KSZ PHY setup with model-specific errata, MDIX, cable diagnostics, statistics, SQI/MSE, clocks, interrupts, in-band configuration, and hardware timestamping support.

## Important APIs/Data Structures

- `struct kszphy_type` describes per-family capabilities such as LED registers, interrupt polarity masks, cable-diagnostic register/pair layout, DLL delay bits, and broadcast/NAND-tree/RMII clock controls.
- `struct kszphy_priv` is the common per-PHY state for KSZ-family drivers. It stores the selected type, optional RMII clock, LED mode, VCT restore state, PTP state, accumulated stats, and clock configuration.
- `struct kszphy_ptp_priv`, `struct lan8814_shared_priv`, `struct lan8814_ptp_rx_ts`, `struct lan8842_priv`, and `struct lanphy_reg_data` support the LAN8814/LAN8841/LAN8842 PTP, package, timestamp, and page-register flows.
- Common helpers include `kszphy_probe()`, `kszphy_config_init()`, `kszphy_config_reset()`, `kszphy_config_intr()`, `kszphy_handle_interrupt()`, `kszphy_suspend()`, `kszphy_resume()`, LED parsing/setup, RMII reference clock selection, and extended register access.
- Model-specific paths include KSZ8041 fiber mode, KSZ8061 power-up/MMD programming, KSZ9021/9031/9131 RGMII skew and delay setup, KSZ9477 errata/SQI/MSE/statistics, KSZ886x/KSZ8081/KSZ9x31/LAN8814 cable tests, LAN8804 internal PHY setup, LAN8814 package/PTP setup, LAN8841 PTP and analog errata, LAN8842 errata/in-band/fast-link-down/stats, and LAN9645X suspend/errata/interrupt handling.
- `ksphy_driver[]` is the large phylib driver table that binds all supported models to the appropriate callbacks.

## Control Flow

For most KSZ devices, probe allocates `kszphy_priv`, records the `kszphy_type`, parses optional LED mode, obtains optional RMII clocks, and derives RMII reference-clock selection. Initialization then disables broadcast address or NAND-tree mode if needed, restores LED/RMII settings, and applies model-specific setup. Autonegotiation and read-status callbacks add MDIX management for KSZ8081, KSZ886x, KSZ9131, and KSZ9477 on top of generic phylib behavior.

Cable tests are started by forcing suitable BMCR or MDI-X state, then polling the hardware LinkMD/VCT test bit until it clears. Per-pair results are translated into ethtool cable result codes and optional fault lengths. Active link partners can cause transient failed tests, so the code retries and reports unresolved pairs as unspecified.

The LAN8814/LAN8842 page-register helpers serialize indirect page access with `phy_lock_mdio_bus()`. LAN8814 and LAN8842 package probes optionally register one shared PTP clock, initialize per-port timestamping hooks, and process TX/RX timestamp FIFOs from interrupt context. LAN8841 instead uses MMD registers and a per-PHY PTP clock, with RX timestamps inserted into packet headers and an auxiliary worker tracking seconds for wrap handling. Interrupt handlers split link/fast-link-fail events from PTP/GPIO capture processing.

## Dependencies

The file depends heavily on phylib, ethtool netlink cable-test APIs, PHY timestamping APIs, PTP clock APIs, packet PTP classification helpers, device-tree property readers, clock framework helpers, GPIO descriptors, and local `phylib.h`. PHY IDs and some register definitions come from `linux/micrel_phy.h`. It uses generic PHY helpers for reset, suspend/resume, status, autonegotiation, MMD unsupported hooks, and link mode capability handling.

## Integration Points

The `module_phy_driver(ksphy_driver)` table integrates the driver with MDIO matching, and `micrel_tbl[]` publishes the supported ID table. Device tree integration includes legacy skew properties, `micrel,force-master`, `micrel,fiber-mode`, `micrel,led-mode`, `micrel,rmii-reference-clock-select-25-mhz`, optional `rmii-ref` clocks, and optional `coma-mode` GPIOs. Ettool integration covers driver stats, PHY stats, cable diagnostics, SQI, MSE snapshots, fast-link-down tunables, timestamping capability reporting, and PHC operations. PTP integration exposes `mii_timestamper` callbacks and registered `ptp_clock_info` objects where hardware and Kconfig support are present.

## Risks

This file has high blast radius because many PHY IDs share common helpers. Changes to `kszphy_config_init()`, suspend/resume, interrupt polarity, or MDIX helpers can affect multiple unrelated devices. RGMII delay/skew programming mixes device-tree values, interface mode defaults, and silicon errata; wrong conversions can break timing margins. Cable-test flows intentionally alter BMCR, master/slave, and MDI-X state, so restore paths and retry behavior are important. PTP code has several queues, locks, and hardware FIFOs; incorrect locking or timestamp matching can leak SKBs, mis-stamp packets, or lose overflow recovery. LAN8814/LAN8842 indirect page access must remain serialized. Model/revision checks gate PTP availability and errata, so broadening an ID match without checking register compatibility is risky.

## Test/Build Signals

Build signals include compiling with and without `CONFIG_PTP_1588_CLOCK`, `CONFIG_NETWORK_PHY_TIMESTAMPING`, and clock/GPIO support. Runtime signals should include MDIO matching for each table entry, successful probe allocation and optional resource acquisition, expected link state and interrupt behavior, suspend/resume recovery with restored LED/RMII/RGMII settings, ethtool cable-test results on open/short/normal cables, ethtool stats/SQI/MSE output where supported, fast-link-down tunable behavior on LAN8842/LAN9645X, and PHC/timestamp tests for LAN8814/LAN8841/LAN8842 variants with both TX and RX timestamp paths.
