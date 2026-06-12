# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9565_1p1_initvals.h

## Purpose
This header defines the AR9565 1.1 initvals layer. It mostly aliases AR9565 1.1 symbols to AR9565 1.0 tables, with a small revision-specific radio postamble override for register values that changed between silicon revisions.

## Important APIs/data structures
- Header guard: `INITVALS_9565_1P1_H`.
- Alias macros include `ar9565_1p1_mac_core`, `ar9565_1p1_baseband_core`, `ar9565_1p1_baseband_postamble`, `ar9565_1p1_radio_core`, `ar9565_1p1_soc_preamble`, `ar9565_1p1_soc_postamble`, RX gain tables, TX gain tables, PCIe PHY L1 handling, fast-clock handling, and Japan 2484 MHz TX FIR data.
- The only locally defined table is `ar9565_1p1_radio_postamble[][5]`, with mode columns for `5G_HT20`, `5G_HT40`, `2G_HT40`, and `2G_HT20`.

## Control flow
The file has no control flow. Runtime selection occurs outside this header: when ath9k identifies AR9565 revision 1.1, it can use the 1.1 symbol names. Most resolve to 1.0 tables through preprocessor aliases, while radio postamble programming uses the local 1.1-specific table.

## Dependencies
- Requires `u32`.
- Depends heavily on `ar9565_1p0_*` symbols being available in the same build unit.
- The local postamble layout must match the same five-column mode-indexing convention as the 1.0 radio postamble.

## Integration points
- Acts as a compatibility/revision shim between generic AR9565 driver selection and the 1.0 initval definitions.
- The local radio postamble is the integration point for the hardware revision delta, while all other driver-facing names remain revision-specific.
- Supports ath9k code that chooses tables by revision without duplicating unchanged AR9565 1.0 data.

## Risks
- Because most definitions are aliases, developers may assume 1.1 is independently configurable when it is actually tied to 1.0 table edits.
- Missing inclusion/order of the 1.0 header would break all aliases.
- The small override table is high-impact: it is the only local silicon-revision distinction and must stay synchronized with hardware requirements.

## Test/build signals
- Build signal: all `ar9565_1p1_*` aliases resolve to visible `ar9565_1p0_*` symbols, and the local radio postamble compiles.
- Runtime signal: AR9565 1.1 devices use the 1.1 radio postamble while preserving otherwise stable behavior from 1.0 tables.
- Hardware checks should compare AR9565 1.0 and 1.1 radio behavior across 2 GHz/5 GHz and HT20/HT40 modes.
