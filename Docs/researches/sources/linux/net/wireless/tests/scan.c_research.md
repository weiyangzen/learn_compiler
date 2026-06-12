# Research: sources/linux/net/wireless/tests/scan.c

## Purpose
`tests/scan.c` provides KUnit coverage for cfg80211 scan/BSS helper behavior, including MBSSID IE generation, malformed IE tolerance, BSS informing and lookup, MLO STA-profile-derived BSS creation, and 6 GHz co-located AP parsing.

## Important APIs/Data Structures
- `struct test_elem` is a compact fixture format for constructing parent/child/result IE streams.
- `gen_new_ie_cases[]` drives `cfg80211_gen_new_ie()` tests for inheritance, fragments, override behavior, empty elements, malformed extended elements, multiple extended elements, and non-inheritance lists.
- `struct inform_bss` tracks callback context and count for `ops->inform_bss`.
- `test_inform_bss_ssid_only()` validates `cfg80211_inform_bss_data()` insertion and lookup by SSID/BSSID.
- `inform_bss_ml_sta_cases[]` builds MLO/RNR/STA-profile cases, including MLD ID, operating class, vendor elements, and NSTR handling.
- `cfg80211_parse_colocated_ap_cases[]` validates `cfg80211_parse_colocated_ap()` for valid and invalid 6 GHz RNR entries.

## Control Flow
- `test_gen_new_ie()` converts fixture arrays into sk_buffs, calls `cfg80211_gen_new_ie()` with full, exact, and insufficient output buffers, and compares result bytes.
- `test_gen_new_ie_malformed()` verifies malformed IE iteration still copies valid leading data from parent or child input.
- `test_inform_bss_ssid_only()` creates a test wiphy, installs an `inform_bss` callback, informs one probe-response BSS, checks returned fields/IEs, and confirms lookup through `cfg80211_get_bss()`.
- `test_inform_bss_ml_sta()` constructs a probe response containing SSID, optional operating class, RNR, fragmented MLE, fragmented STA profile, optional vendor elements, and post-MLE vendor data; it verifies both reporter and generated link BSSes.
- `test_cfg80211_parse_colocated_ap()` builds RNR data, invokes parser, checks list count and selected AP fields, then frees the list.
- Three suites are registered: `cfg80211-ie-generation`, `cfg80211-inform-bss`, and `cfg80211-scan-6ghz`.

## Dependencies
- Includes cfg80211, KUnit, KUnit sk_buff helpers, local `../core.h`, local `util.h`, and mac80211 internal helpers for element construction/fragmentation.
- Imports `EXPORTED_FOR_KUNIT_TESTING` for test-visible cfg80211 symbols.
- Depends heavily on implementations in `scan.c`.

## Integration Points
- Built into `cfg80211-tests` through the tests Makefile.
- Uses `T_WIPHY()` from `util.h`/`util.c` to allocate a minimal wiphy with 2 GHz channels.
- Calls cfg80211 exported or KUnit-visible APIs directly and validates BSS cache behavior observable through lookup APIs.

## Risks
- The MLO fixture is dense and manually laid out; structure layout changes or spec updates can invalidate assumptions around common info length, STA profile offsets, and expected IE lengths.
- Tests are strong for selected parser paths but do not cover all allocation failures, all invalid lengths, or all 6 GHz power-type rejection paths.
- The test includes mac80211 internal helper headers, so it is coupled to local helper availability beyond public cfg80211 APIs.

## Test/Build Signals
- Enabled by `CONFIG_CFG80211_KUNIT_TEST`.
- Expected KUnit suite names are `cfg80211-ie-generation`, `cfg80211-inform-bss`, and `cfg80211-scan-6ghz`.
- Failures usually indicate regressions in IE inheritance/fragment handling, BSS insertion and lookup, MLO link synthesis, or RNR co-located AP parsing.
