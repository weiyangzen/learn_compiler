# Research: sources/linux/drivers/net/phy/icplus.c

## Purpose
`icplus.c` supports several ICPlus PHYs and switch-PHY variants: IP175C, IP1001, IP101A, and IP101G. It includes switch reset/setup logic, RGMII delay configuration, Auto Power Saving, IP101A/IP101G runtime detection, MDIX control/status, interrupts, package pin muxing, and IP101G hardware statistics.

## Important APIs and Data Structures
- `struct ip101a_g_phy_priv` stores the selected RXER/INTR_32 pin function and accumulated IP101G statistics.
- `struct ip101g_hw_stat` defines IP101G statistic names and the page containing the counter.
- `icplus_driver[]` contains four driver entries with different callback sets for IP175C, IP1001, IP101A, and IP101G.
- IP101A and IP101G share the same PHY ID; `.match_phy_device` differentiates them by probing for a functional page register.
- IP101A fakes page operations by accepting only `IP101G_DEFAULT_PAGE`, while IP101G uses the real page-control register.

## Control Flow
- IP175C config performs a one-time full switch reset through raw bus writes to PHY addresses 29/30, enables IP175C mode, configures MII0 speed/duplex, resets switch ports, and forces non-WAN ports to running 100/full carrier-on state.
- IP1001 config enables Auto Power Saving and, for RGMII modes, programs RX/TX clock phase bits according to the interface variant.
- IP101A/G probe allocates private state and validates mutually exclusive `icplus,select-rx-error` and `icplus,select-interrupt` properties.
- IP101A config enables APS and then optionally muxes the 32-pin RXER/INTR pin. IP101G config enables counters, configures clear-on-read counter behavior, and applies the same pin mux.
- IP101A/G status uses `genphy_read_status()`, then reads vendor registers on the default page to expose `mdix_ctrl` and current `mdix` state.
- IP101A/G autoneg applies requested MDIX mode before generic autonegotiation.
- Interrupt setup reads/clears status, writes interrupt pin enable or all-mask values, and the handler triggers phylib on speed, duplex, or link changes.
- IP101G stats read page-specific counter registers, accumulate them in software, and expose names through ethtool stats callbacks.

## Dependencies
- Phylib generic helpers for reset, autonegotiation, suspend/resume, status, paged register access, interrupts, and ethtool statistics.
- Device property API for pin mux options.
- Raw `mdiobus_read()`/`mdiobus_write()` for IP175C switch-wide operations outside a single PHY address.

## Integration Points
- Device-tree or firmware properties control the IP101GR 32-pin RXER/interrupt pin selection.
- MAC interface mode controls IP1001 RGMII clock phase delay behavior.
- IP101A/G MDIX state integrates with ethtool through `phydev->mdix_ctrl` and `phydev->mdix`.
- IP101G ethtool stats expose `phy_crc_errors` and `phy_symbol_errors`.
- IP175C non-WAN ports are treated as always-up switch ports rather than normal PHY links.

## Risks
- IP175C uses a static `full_reset_performed`, so only the first instance performs the switch reset sequence.
- IP101A/IP101G detection writes `0xffff` to the page-control register and restores the old value; failures in this sequence can affect page state.
- The RXER/INTR_32 pin is mutually exclusive; wrong platform properties can disable either error signaling or interrupts.
- Counter reads accumulate software totals and report `U64_MAX` on read error; callers must distinguish that sentinel.
- Switch ports on IP175C bypass normal status reads, which is intentional but easy to misinterpret as missing link checks.

## Test and Build Signals
- Build should cover all four driver entries and paged read/write callbacks.
- Hardware validation should include IP175C WAN and non-WAN ports, IP1001 RGMII delay modes, IP101A and IP101G matching, RXER/INTR pin property combinations, interrupt handling, MDIX forced/auto modes, and IP101G stats accumulation/clear-on-read behavior.
