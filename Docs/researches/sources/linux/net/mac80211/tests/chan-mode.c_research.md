# Research: sources/linux/net/mac80211/tests/chan-mode.c

## Purpose
`chan-mode.c` is a parameterized KUnit suite for `ieee80211_determine_chan_mode()`. It verifies how mac80211 chooses or downgrades connection mode and bandwidth across HT, VHT, HE, and EHT capabilities, required membership selectors, strict capability masking, AP basic MCS requirements, and puncturing constraints.

## Important APIs/data structures
- `struct determine_chan_mode_case` describes each scenario: starting connection mode, expected mode, strict flag, userspace selector overrides, HT/VHT masks, AP basic VHT/HE MCS fields, EHT MCS 7 minimum NSS, disabled subchannels, EHT bandwidth, expected bandwidth limit, and expected error.
- `KUNIT_ARRAY_PARAM_DESC()` generates parameter descriptions from case `desc` strings.
- `test_determine_chan_mode()` builds synthetic BSS IEs and invokes `ieee80211_determine_chan_mode()`.
- The test uses `T_SDATA(test)` from the mac80211 test utilities and imports `EXPORTED_FOR_KUNIT_TESTING`.

## Control flow
Each parameter case initializes a connection settings object and synthetic `cfg80211_bss` containing supported rates, HT/VHT/HE/EHT capabilities, and operations. The test sets hardware flags such as strict mode and disallow-puncturing, applies capability masks to managed-mode data, optionally marks userspace-supported selectors, assigns BSS IE storage, calls `ieee80211_determine_chan_mode()` under RCU, frees valid parse results, and asserts either an expected error or the final connection mode and bandwidth limit.

## Dependencies
The test depends on KUnit, cfg80211/mac80211 capability definitions, `util.h` test scaffolding, RCU-protected `cfg80211_bss_ies`, synthetic test sdata/band data, and the exported `ieee80211_determine_chan_mode()` helper.

## Integration points
This suite validates MLME association-mode selection logic without needing a real AP. It exercises element parsing and connection capability negotiation through the same structures used by managed station association code.

## Risks
Synthetic IE byte arrays must match the parser's expected layout; a malformed test fixture could test parser rejection rather than channel-mode logic. Cases rely on the test utility's 5 GHz band capabilities, so utility changes can alter expected modes. The test frees `elems` before assertions that only inspect the pointer value, which is acceptable here but makes the pointer unusable after the free.

## Test/build signals
The suite registers as `mac80211-mlme-chan-mode`. Passing cases signal that mode downgrade, required selector rejection, strict capability masks, basic MCS checks, and EHT puncturing downgrade behavior remain consistent.
