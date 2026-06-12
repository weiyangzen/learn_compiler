# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_gmac.h

## Purpose

This header defines the small GMAC-specific contract used by the GMAC implementation and generic MAC layer. It names GMAC port modes, duplex modes, a snapshot structure for selected port-mode registers, and the fixed GMAC register-dump size.

## Important APIs/Data Structures

- `enum hns_port_mode` enumerates GMAC operating modes for MII, GMII, RGMII, SGMII, and the 10G SGMII-coded value.
- `enum hns_gmac_duplex_mdoe` represents half or full duplex as read from GMAC hardware.
- `struct hns_gmac_port_mode_cfg` groups port mode, frame size, runt threshold, pad/CRC/autoneg flags, and RX runt/strip-pad flags.
- `ETH_GMAC_DUMP_NUM` defines the number of 32-bit register slots returned by the GMAC register dump.

## Control Flow

- `hns_dsaf_gmac.c` reads GMAC registers into `struct hns_gmac_port_mode_cfg` and translates `enum hns_port_mode` to generic MAC speed values.
- Generic MAC code does not manipulate these types directly except through the `struct mac_driver` callbacks created by `hns_gmac_config()`.
- Register-dump callers use the count constant through the GMAC driver's `get_regs_count` callback.

## Dependencies

- Includes `hns_dsaf_mac.h` for shared MAC types and the `hns_gmac_config()` declaration path.
- The enum values must match GMAC hardware register encodings expected by `hns_gmac_adjust_link()` and `hns_gmac_get_info()`.

## Integration Points

- `hns_dsaf_gmac.c` is the primary consumer of every type in this header.
- The register-dump count contributes to the HNAE register dump length through the generic MAC wrapper and AE adapter.
- Port mode values are part of the translation between firmware-selected PHY interface and GMAC register programming.

## Risks

- The enum name `hns_gmac_duplex_mdoe` contains a typo but is part of this source contract; changing it would require coordinated edits.
- The `GMAC_10000M_SGMII` enum entry is present even though the GMAC adjust path supports only 10/100/1000 Mbps.
- Any mismatch between `ETH_GMAC_DUMP_NUM` and the implementation's filled register slots would corrupt diagnostic buffer interpretation.

## Test/Build Signals

- Build signal: `hns_dsaf_gmac.c` must compile against these enum and structure definitions.
- Diagnostic signal: GMAC register dumps should always reserve 96 32-bit words.
- Link signal: `hns_gmac_get_info()` should interpret register port modes using the enum values defined here.
