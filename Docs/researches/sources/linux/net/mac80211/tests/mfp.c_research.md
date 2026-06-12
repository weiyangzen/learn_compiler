# Research: sources/linux/net/mac80211/tests/mfp.c

## Purpose
`mfp.c` is a parameterized KUnit suite for management frame protection acceptance logic. It checks whether `ieee80211_drop_unencrypted_mgmt()` accepts or drops public action, protected dual action, deauth/disassoc, and robust action frames under different station, MFP, decryption, unicast, and association states.

## Important APIs/data structures
- `struct mfp_test_case` captures frame description, whether a station exists, whether MFP is enabled, decryption status, unicast/multicast address, association state, category/action/subtype, and expected `ieee80211_rx_result`.
- `accept_mfp_cases[]` covers public action behavior, protected dual behavior, pre-key deauth/disassoc exceptions, and block-ack robust action handling.
- `accept_mfp()` creates a synthetic `ieee80211_rx_data`, static `sta_info`, RX status, management header, action or reason-code body, then calls `ieee80211_drop_unencrypted_mgmt()`.

## Control flow
For each parameter, the test clears the static station, sets `WLAN_STA_MFP` and raw association bit as requested, allocates an SKB, marks RX decrypted/protected state if needed, switches the destination between multicast and unicast, appends the management header/body, and asserts that the helper returns the expected drop/continue code.

## Dependencies
The test depends on KUnit, `kunit/skbuff.h`, `ieee80211_i.h`, `sta_info.h`, RX status flags, management frame constants, and the exported-for-KUnit `ieee80211_drop_unencrypted_mgmt()` function.

## Integration points
This suite validates RX management filtering behavior that protects associated MFP stations while preserving required acceptance of public action and early deauth/disassoc frames. It uses real `sta_info` flags so it exercises the same flag contract as the RX path.

## Risks
The test uses a static zeroed `sta_info` and raw flag setting for association, so it does not exercise full station state transitions or key installation. One disassociation fixture sets `IEEE80211_STYPE_DEAUTH` while described as disassoc, which may limit subtype-specific coverage. The suite focuses on selected categories and does not exhaustively cover all robust management categories.

## Test/build signals
The suite registers as `mac80211-mfp`. Passing parameters indicate stable acceptance/drop results for MFP-protected, unprotected, public, protected dual, and robust action management frames.
