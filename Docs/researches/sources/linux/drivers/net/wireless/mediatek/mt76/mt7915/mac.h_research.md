# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/mac.h

## Purpose
This header defines MT7915 MAC bitfields for TX-free/TX-status parsing and DFS radar detector data structures shared by MAC and MCU code.

## Important APIs/data structures
- TX-free macros describe version, MSDU counts, status bits, MPDU-header markers, and MSDU ID extraction for legacy and v3 formats.
- TX status macros expose final MPDU, QoS, TX counts, timing, byte counts, noise, RCPI, failure, and retry fields.
- `struct mt7915_dfs_pulse` stores pulse threshold parameters.
- `struct mt7915_dfs_pattern` is a packed firmware-facing radar pattern descriptor.
- `struct mt7915_dfs_radar_spec` combines a pulse threshold with 16 radar patterns.

## Control flow
The header contains no executable control flow. Its macros are consumed by descriptor parsers in `mac.c`, especially tx-free and TX status handling, while DFS structures are initialized as static regulatory-region tables in `mac.c` and sent/configured through MCU radar detector paths.

## Dependencies
It includes `../mt76_connac2_mac.h`, so it builds on common connac2 MAC descriptor definitions. It depends on Linux bit macros (`BIT`, `GENMASK`) and packed-structure layout for firmware-compatible radar pattern data.

## Integration points
`mac.c` uses the TX-free macros to release tokens and update retry/failure stats, and uses DFS structures for ETSI/FCC/JP radar specs. MCU code that accepts radar patterns must match the packed layout defined here.

## Risks
Descriptor bit definitions are hardware ABI. Wrong masks or v3/legacy selection can leak tokens, misreport failures, or skip tx-free entries. Radar pattern structure layout is packed and firmware-facing; changing field order or size would break radar detection setup.

## Test/build signals
Build signals are successful inclusion from `mac.c`. Runtime signals include correct TX-free parsing across hardware versions, sane TX status/noise/RCPI stats, and successful DFS radar detector initialization for each regulatory region.
