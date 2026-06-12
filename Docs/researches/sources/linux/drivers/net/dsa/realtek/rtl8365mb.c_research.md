# Research: sources/linux/drivers/net/dsa/realtek/rtl8365mb.c

## Purpose
This file is the Realtek DSA subdriver for RTL8365MB-family switches managed through the common Realtek SMI/MDIO infrastructure. It covers chip detection, reset, vendor initialization jam tables, CPU tag configuration, RGMII external-interface setup, integrated PHY access, MIB/statistics reporting, per-port IRQ demultiplexing, STP state programming, MTU limits, and module registration for both SMI and MDIO management transports.

## Important APIs/Data Structures
The main runtime state is `struct rtl8365mb`, which hangs off `realtek_priv::chip_data` and stores the selected `rtl8365mb_chip_info`, CPU tag settings, IRQ number, MIB lock, and per-port `rtl8365mb_port` data. `struct rtl8365mb_chip_info` maps chip IDs and revisions to external-interface capabilities and initialization jam tables. `struct rtl8365mb_cpu` describes the hardware CPU tagging mode, trap port, tag position, and tag format. The DSA surface is `rtl8365mb_switch_ops`, while Realtek common probing calls into `rtl8365mb_ops` for detection and PHY register access.

## Control Flow
Module init registers an MDIO driver first and then an SMI platform driver, both using the same OF match data and `rtl8365mb_variant`. Probe is handled by common Realtek code, which later calls `rtl8365mb_detect()` to read the chip ID/version, choose a `rtl8365mb_chip_info`, initialize port counts, and seed CPU tag defaults. DSA setup resets the chip, writes chip-specific and common jam tables, tries to install the cascaded IRQ domain, configures CPU tagging, initializes each used port with CPU-only isolation and disabled learning, sets global frame size, registers the user MDIO bus, and initializes deferred stats polling. Phylink callbacks configure RGMII delay/mode during `mac_config`, force link parameters on link-up, and force the external link down on link-down.

## Dependencies
The driver depends on the Realtek common `realtek_priv`, `realtek_variant`, `realtek_smi_probe`, `realtek_mdio_probe`, and `rtl83xx_*` helpers. Register access is via `regmap`, with `map_nolock` used for multi-register PHY OCP operations under `rtl83xx_lock()`. DSA, phylink, irqdomain, OF IRQ parsing, bridge flags, VLAN/ethernet constants, and ethtool statistic structures provide the Linux networking integration.

## Integration Points
DSA integrates through tag protocols `DSA_TAG_PROTO_RTL8_4` and `DSA_TAG_PROTO_RTL8_4T`, `rtl8365mb_switch_ops`, and `rtl8365mb_phylink_mac_ops`. Integrated PHYs are exposed through `rtl83xx_setup_user_mdio()`, which calls this file's PHY read/write callbacks. The optional interrupt-controller child node is mapped to per-port nested IRQs for PHY link events. Ettool integration includes generic string/stat callbacks, `get_stats64`, and structured PHY/MAC/control stats.

## Risks
Only RGMII is implemented even though the chip-info table advertises hardware with MII, TMII, RMII, SGMII, and HSGMII capabilities; unsupported external modes silently remain TODO paths. Jam tables are vendor-derived magic values and are tightly coupled to chip revision. The interrupt controller cannot mask individual ports. MIB reads require blocking register sequences, so stale `get_stats64` data is possible between polling intervals. CPU tag position changes must stay synchronized with the selected DSA tagger.

## Test/Build Signals
A useful build signal is successful compilation with the Realtek DSA namespace imports and both SMI/MDIO driver registrations. Runtime signals include chip detection logs for supported IDs, DSA switch registration, working user MDIO PHY reads, RGMII fixed-link bring-up, per-port link IRQs, valid ethtool counters, and successful switching between `rtl8_4` and `rtl8_4t` tag protocols.
