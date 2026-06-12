# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tests/rx.c

## Purpose
`tests/rx.c` is a KUnit suite for RX duplicate detection in the MLD driver. It verifies frame-type filtering, retry handling, QoS/non-QoS TID selection, invalid TID behavior, and A-MSDU same-PN allowances.

## Important APIs/Data Structures
The parameter table `is_dup_cases[]` defines synthetic RX frame fields, initial duplicate-state fields, and expected duplicate result/status flags. Helpers allocate and initialize `iwl_mld_rxq_dup_data`, fill an `ieee80211_hdr`, and fill an `iwl_rx_mpdu_desc`. The function under test is `iwl_mld_is_dup()`.

## Control Flow
Each test creates a station VIF fixture, allocates duplicate data for one RX queue, initializes last sequence/subframe state, creates the RX header and MPDU descriptor, calls `iwl_mld_is_dup()`, and checks both the boolean duplicate result and `ieee80211_rx_status.flag`.

## Dependencies
It depends on KUnit, `utils.h`, `iwl-trans.h`, `mld.h`, `sta.h`, mac80211 frame helpers, and RX descriptor constants.

## Integration Points
The suite validates RX path behavior that consumes `struct iwl_mld_rxq_dup_data` from `sta.h` and affects whether frames are dropped or marked with `RX_FLAG_DUP_VALIDATED`/`RX_FLAG_ALLOW_SAME_PN`.

## Risks
The test assumes a single RX queue and does not cover concurrent queue updates or encrypted PN validation beyond status flags. It does not test fragmented frames because the production duplicate helper is expected not to see them.

## Test/Build Signals
The suite registers as `iwlmld-rx-is-dup`. Passing cases are direct regression signals for duplicate detection semantics, especially retry and A-MSDU subframe handling.
