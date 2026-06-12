# Research: sources/linux/drivers/net/dsa/lantiq/mxl-gsw1xx.c

## Purpose
This file is the MDIO-attached DSA front end for standalone Intel/MaxLinear GSW1xx switches. It implements MDIO-windowed regmap access, validates chip identity, initializes GSWIP common state, supplies GSW1xx hardware descriptors, and implements the SerDes/SGMII phylink PCS used by applicable ports.

## Important APIs/Data Structures
- `struct gsw1xx_priv` wraps the MDIO device, SMDIO base-window state, per-block regmaps, phylink PCS, delayed autoneg work, selected TBI interface, and embedded `gswip_priv`.
- `gsw1xx_regmap_bus` maps regmap reads/writes onto MDIO transactions after programming `GSW1XX_SMDIO_BADR`.
- `gsw1xx_pcs_ops` implements PCS enable/disable, state read, configuration, autoneg restart, and forced link-up state.
- `gsw1xx_phylink_get_caps()` and `gsw150_phylink_get_caps()` publish per-device port capabilities.
- `gsw12x_data`, `gsw140_data`, `gsw141_data`, and `gsw150_data` describe hardware variants for the common core.
- `gsw1xx_probe()` is the MDIO driver entry.

## Control Flow
Probe allocates state, initializes switch/MDIO/MII/SGMII/GPIO/clock/shell regmaps over MDIO, validates manufacturer and part-number registers, initializes the SerDes PCS when the hardware descriptor uses one, configures GPIO muxing for external PHY access, reads `GSWIP_VERSION`, initializes delayed work for clearing `RANEG`, calls `gswip_probe_common()`, logs the part number, and stores common private data as driver data. Remove and shutdown unregister or shut down DSA and cancel delayed PCS work.

## Dependencies
The file depends on MDIO devices, regmap custom buses, DSA, phylink PCS, PHY common property helpers for manual polarity, delayed work, OF match data, and shared GSWIP common code. It includes `mxl-gsw1xx.h` for register definitions and `mxl-gsw1xx_pce.h` for PCE microcode.

## Integration Points
The embedded `gswip_priv` lets standalone GSW1xx switches reuse `lantiq_gswip_common.c`. Variant descriptors select allowed CPU ports, tag protocol `DSA_TAG_PROTO_MXL_GSW1XX`, PCE microcode, MII register layout, 2.5G support, port setup, and optional PCS selection. The PCS integrates with common phylink via the descriptor's `mac_select_pcs` hook.

## Risks
All register access depends on correct SMDIO base-window management under the MDIO bus lock. PCS configuration has hardware-specific reset, polarity, clock, and autoneg quirks, including a delayed manual clear of `RANEG`. GSW150 has uncertain shared slew configuration. The source contains duplicated lines in the PCS reset path, which is a build/review risk. Interface-mode mistakes can disrupt SGMII, 1000Base-X, or 2500Base-X links.

## Test/Build Signals
Build with `CONFIG_NET_DSA_MXL_GSW1XX`. Runtime signals include successful manufacturer ID validation, part-number log, DSA registration through `gswip_probe_common()`, working MDIO-windowed regmap reads, correct MXL tag traffic, PCS link establishment on SGMII/1000Base-X/2500Base-X variants, and no stale delayed work on remove/shutdown.
