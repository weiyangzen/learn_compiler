# Research: sources/linux/drivers/net/phy/mscc/mscc_main.c

## Purpose

This is the primary Microsemi VSC85xx PHY driver. It registers the supported PHY IDs, implements common phylib hooks, configures LED modes, Wake-on-LAN, MDIX, downshift, RGMII delays, package-level firmware/SerDes initialization, interrupt handling, MACsec/PTP startup for VSC8584-class devices, and ethtool statistics.

## Important APIs and Data Structures

- `struct vsc85xx_probe_config` parameterizes probe behavior for basic single PHYs, VSC8514, VSC8574, and VSC8584-class package devices.
- `vsc85xx_driver[]` is the module's `struct phy_driver` table and binds PHY IDs to config, interrupt, WOL, LED, stats, in-band, PTP, and MACsec-capable hooks.
- `phy_base_read()` and `phy_base_write()` access package-base registers while requiring the MDIO bus lock.
- `vsc85xx_csr_read()` and `vsc85xx_csr_write()` implement 32-bit CSR accesses through paged 16-bit PHY registers.
- `vsc8584_cmd()` sends commands to the embedded 8051 processor and waits for command completion/failure.
- `phy_update_mcb_s6g()` and `phy_commit_mcb_s6g()` trigger 6G SerDes MCB read/write operations used by the SerDes helper.

## Control Flow

Probe enters through one of `vsc85xx_probe()`, `vsc8514_probe()`, `vsc8574_probe()`, or `vsc8584_probe()`, each passing a config to `vsc85xx_probe_common()`. Common probe allocates `struct vsc8531_private`, optionally joins a package, initializes stats/LED metadata, performs one-time PTP package setup for VSC8584-class devices, probes per-port PTP state, and parses legacy LED mode properties unless a `leds` child node exists.

Common single-PHY initialization uses `vsc85xx_config_init()`: default RGMII configuration, interface selection, edge-rate control, optional VSC8531 pre-init sequence, EEE sequence, and LED setup. Package PHYs use `vsc8584_config_init()` or `vsc8514_config_init()`: one-time package pre-init, firmware CRC/patching, 8051 reset/deassert sequencing, host SerDes mode selection, COMA release where needed, then per-port MACsec/PTP init, media mode, RGMII delay setup, soft reset, and LED programming.

Interrupt handling splits between basic `vsc85xx_handle_interrupt()` and VSC8584 `vsc8584_handle_interrupt()`. The latter checks timestamp interrupts, MACsec external interrupts, and link-change interrupts. `vsc85xx_config_intr()` enables or disables global interrupt masks and delegates timestamp/MACsec interrupt setup.

## Dependencies

The file depends on phylib, firmware loading, device tree helpers, netdevice/ethtool LED APIs, and local MSCC headers. It calls into the assigned sibling files through `vsc85xx_sd6g_config_v2()`, `vsc8584_macsec_init()`, `vsc8584_ptp_init()`, `vsc8584_ptp_probe()`, `vsc8584_ptp_probe_once()`, `vsc8584_ptp_deinit()`, `vsc8584_config_ts_intr()`, `vsc8584_handle_ts_interrupt()`, `vsc8584_config_macsec_intr()`, and `vsc8584_handle_macsec_interrupt()`.

## Integration Points

- Main integration point with the kernel is `module_phy_driver(vsc85xx_driver)`.
- The firmware integration points are `request_firmware()` for VSC8584 and VSC8574 Rev-B 8051 firmware plus `MODULE_FIRMWARE()` declarations.
- Package integration uses `devm_phy_package_join()`, `phy_package_init_once()`, and `phy_package_probe_once()` so shared hardware is initialized once.
- PTP/MACsec are initialized from VSC8584-class `config_init`; their interrupt setup is folded into the common interrupt configuration path.
- LED integration exposes brightness and hardware-trigger callbacks through `struct phy_driver`.

## Risks

- Several package and CSR helpers require `mdio_lock`; misuse outside the documented locking context can corrupt page/CSR accesses.
- Firmware patch failure is sometimes downgraded to a warning, leaving hardware in a potentially non-optimal state.
- Long pre-init register tables encode silicon characterization values with little semantic information, making accidental edits hard to review.
- `vsc85xx_config_intr()` calls VSC8584 MACsec/PTP interrupt configuration for the common path; unsupported devices rely on those helper functions being harmless for their IDs or state.
- Device tree LED fallback uses a legacy property path unless a `leds` child exists, so mixed configurations need careful validation.

## Test and Build Signals

Compile coverage should include the MSCC driver with firmware names, MACsec, timestamping, and LED trigger support combinations. Runtime validation needs representative single PHYs and package PHYs: probe/package join, one-time init ordering, firmware CRC/patch path, QSGMII/SGMII/RGMII interface selection, interrupt enable/disable, link change handling, WOL, downshift, MDIX, ethtool stats accumulation, LED brightness and hardware triggers, in-band SGMII/QSGMII controls, MACsec init, and PTP init/deinit.
