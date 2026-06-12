# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9462_2p1_initvals.h

## Purpose

`ar9462_2p1_initvals.h` defines the AR9462 2.1 revision-specific initialization layer. It mostly reuses AR9462 2.0 tables through macros and provides only the local 2.1 deltas for MAC core, baseband postamble, and SOC preamble data.

## Important APIs/Data Structures

- Header guard: `INITVALS_9462_2P1_H`.
- Alias macros map most 2.1 public names to 2.0 equivalents, including MAC postamble, baseband core, radio core/postamble, SOC postamble, sys2ant radio postamble, common and mixed RX gain, no-XLNA and 5G-XLNA RX gain, low/high/mixed TX gain, fast-clock, Japan FIR, and PCIe PHY clock-request tables.
- Local arrays:
  - `ar9462_2p1_mac_core[][2]` provides the 2.1 MAC core register list.
  - `ar9462_2p1_baseband_postamble[][5]` provides mode-specific 2.1 baseband postamble values.
  - `ar9462_2p1_soc_preamble[][2]` provides 2.1 SOC preamble rows.

## Control Flow

There is no executable control flow in this header. The AR9462 2.1 hardware branch uses 2.1 symbol names, and the preprocessor resolves most of them to 2.0 tables. During initialization, external code writes the local 2.1 arrays for MAC core, baseband postamble, and SOC preamble while writing inherited 2.0 arrays for the rest of the bring-up sequence.

## Dependencies

- Requires `u32` and the ath9k initialization type context.
- Strongly depends on `ar9462_2p0_initvals.h`; most exported 2.1 names are aliases to 2.0 symbols.
- Depends on the shared AR9003 init-array convention for `[2]` and `[5]` arrays.
- Any consumer using a 2.1 name must include this header after or with the 2.0 definitions so macro targets are available.

## Integration Points

- Local `ar9462_2p1_mac_core`, `ar9462_2p1_baseband_postamble`, and `ar9462_2p1_soc_preamble` populate the revision-specific split init arrays.
- Aliased 2.0 symbols populate radio, baseband core, postamble, RX gain, TX gain, fast-clock, Japan FIR, and PCIe PHY descriptors for AR9462 2.1.
- Mixed RX gain and XLNA-only paths integrate through aliases to the 2.0 mixed-gain support.

## Risks

- The header's behavior is mostly indirect. A change in 2.0 data can alter 2.1 initialization even if this file does not change.
- Adding a local 2.1 table without updating aliases and init dispatch could leave consumers still using the 2.0 table.
- The local baseband postamble is mode-specific; column order mistakes would affect channel-mode programming.
- Because it is a delta layer, review should compare both 2.1 and 2.0 tables to understand full device behavior.

## Test/Build Signals

- Build signal: all macro targets from the 2.0 header resolve and the three local arrays compile with expected dimensions.
- Static signal: only intended revision deltas should be local; inherited names should remain deliberate aliases.
- Runtime signal: AR9462 2.1 hardware should reset and pass association/RX/TX tests with both local 2.1 deltas and inherited 2.0 gain, radio, fast-clock, and PCIe behavior.
