# Research: sources/linux/net/mac80211/tests/tpe.c

## Purpose
This file defines a KUnit suite named `mac80211-tpe` for Transmit Power Envelope (TPE) handling in mac80211. It focuses on validating two behaviors: channel-definition subchannel offset calculation and reordering/truncating parsed PSD power arrays when the AP channel definition differs from the channel definition actually used by the station.

## Important APIs/Data Structures
The test uses static `struct ieee80211_channel` objects for representative 6 GHz control channels and embeds them into `struct cfg80211_chan_def` instances. `struct subchan_test_case` carries a channel definition, subchannel granularity `n`, and expected offset for `ieee80211_calc_chandef_subchan_offset()`. `struct psd_reorder_test_case` carries AP and used channel definitions plus input/output `struct ieee80211_parsed_tpe_psd` values for `ieee80211_rearrange_tpe_psd()`.

The KUnit parameterization is provided through `KUNIT_ARRAY_PARAM_DESC()` for both case arrays and `KUNIT_CASE_PARAM()` in `tpe_test_cases`. Assertions use `KUNIT_ASSERT_EQ()`, `KUNIT_EXPECT_EQ()`, and `KUNIT_EXPECT_MEMEQ()` to validate prerequisites and results.

## Control Flow
`subchan_offset()` receives one parameterized case, first verifies that the provided channel definition is valid with `cfg80211_chandef_valid()`, then calls `ieee80211_calc_chandef_subchan_offset()` and compares the returned offset to the expected value. Cases cover identical widths, 320 MHz split lower/upper usage, and 80+80 MHz primary/secondary ordering.

`psd_reorder()` copies the input PSD structure, validates both channel definitions, calls `ieee80211_rearrange_tpe_psd()`, and compares the full resulting structure against the expected output. The cases exercise no-op reordering, shrinking a 320 MHz AP PSD to 160 MHz used bandwidth, and extracting/reordering lower, upper, or split 80 MHz PSD chunks.

The suite is registered by `kunit_test_suite(tpe)`, so kernel KUnit discovery runs the two parameterized tests as part of the `mac80211-tpe` suite.

## Dependencies
The file includes `<kunit/test.h>` and `../ieee80211_i.h`. It depends on cfg80211 channel-width constants such as `NL80211_CHAN_WIDTH_20`, `NL80211_CHAN_WIDTH_80P80`, `NL80211_CHAN_WIDTH_160`, and `NL80211_CHAN_WIDTH_320`, plus the 6 GHz band constant. It also imports the `EXPORTED_FOR_KUNIT_TESTING` namespace, indicating that at least some functions under test are exported specifically for KUnit access.

## Integration Points
The direct integration points are `cfg80211_chandef_valid()`, `ieee80211_calc_chandef_subchan_offset()`, and `ieee80211_rearrange_tpe_psd()`. The tests encode expectations about how 6 GHz 320 MHz and 80+80 MHz channel layouts map into subchannel indices and PSD arrays. Any implementation change in channel offset math or TPE PSD layout must keep these expectations aligned or update the tests deliberately.

## Risks
The test data intentionally includes some 80+80 MHz channel definitions marked as not necessarily valid in comments, so these cases are behavioral probes rather than full regulatory/channel-plan models. The expected PSD filler value `127` is hard-coded in output structures, making the tests sensitive to sentinel-value changes. The full-structure `KUNIT_EXPECT_MEMEQ()` catches accidental field changes but can also make padding or future structure-layout changes visible if the structure grows.

## Test/Build Signals
Successful build requires KUnit and the mac80211 internals exposing the tested helpers to the `EXPORTED_FOR_KUNIT_TESTING` namespace. Runtime signal is the `mac80211-tpe` KUnit suite passing all parameterized `subchan_offset` and `psd_reorder` cases. Failures should identify the case by the descriptive parameter text supplied through `KUNIT_ARRAY_PARAM_DESC()`.
