# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tests/agg.c

## Purpose
`tests/agg.c` is a KUnit suite for MLD RX aggregation reorder-buffer behavior. It checks how `iwl_mld_reorder()` handles invalid BAIDs, multicast/non-QoS frames, old sequence numbers, duplicates, in-order and out-of-order releases, sequence wraparound, and A-MSDU subframes.

## Important APIs/Data Structures
The central test table is `reorder_buffer_cases[]`, which describes RX packet fields, initial reorder buffer state, and expected result. Helpers build `iwl_rx_mpdu_desc`, fake SKBs, `iwl_mld_baid_data`, and `iwl_mld_reorder_buffer`. Static stubs replace `iwl_mld_pass_packet_to_mac80211()` to capture released SKBs and `iwl_mld_fw_sta_id_mask()` to compute a test station mask.

## Control Flow
Each parameterized test creates a station VIF fixture, builds one RX SKB and descriptor, initializes BA data and reorder entries, calls `iwl_mld_reorder()` under RCU read lock, then asserts the reorder result, buffer head sequence, stored-count, and release order.

## Dependencies
The file depends on KUnit, KUnit static stubs, KUnit SKB allocation, `utils.h`, `mld.h`, `sta.h`, `agg.h`, and `rx.h`. It relies on helper fixture allocation from `tests/utils.c`.

## Integration Points
The tests cover reorder logic used by the RX path and station firmware-ID mapping from `sta.c`. The fake packet pass hook simulates delivery to mac80211 without invoking the real stack.

## Risks
The suite assumes one RX queue and a BA window size of 64. It validates many edge cases but does not cover timer-driven release, multi-queue behavior, or full mac80211 RX side effects. Static stubs must match exported symbols and signatures.

## Test/Build Signals
The suite registers as `iwlmld-reorder-buffer` and is built through `tests/Makefile` when `CONFIG_IWLWIFI_KUNIT_TESTS` is enabled. Passing parameter cases are strong regression signals for reorder-buffer sequencing.
