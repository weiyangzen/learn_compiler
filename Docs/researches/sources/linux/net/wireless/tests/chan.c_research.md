# Research: sources/linux/net/wireless/tests/chan.c

## Purpose
`chan.c` is a KUnit suite for cfg80211 channel definition compatibility, especially 6 GHz channel-width and puncturing cases.

## Important APIs/Data Structures
- Static `struct ieee80211_channel` instances represent 6 GHz channels 1, 5, and 105.
- `struct chandef_compat_case` stores a description, two `struct cfg80211_chan_def` values, and whether they should be compatible.
- `chandef_compat_cases[]` covers identical widths, 20 MHz inside 320 MHz, mismatched channels, primary-channel relationships, and punctured secondary cases.
- `test_chandef_compat()` calls `cfg80211_chandef_valid()` and `cfg80211_chandef_compatible()`.

## Control Flow
- KUnit parameter generation iterates `chandef_compat_cases[]`.
- Each case fills `c1` from `c2` for identical tests when `c1.chan` is absent, validates both chandefs, compares compatibility in both argument orders, and expects the API to return the compatible broader/narrower definition pointer or NULL.
- The suite is registered as `cfg80211-chandef-compat`.

## Dependencies
- Includes `net/cfg80211.h` and `kunit/test.h`.
- Imports the `EXPORTED_FOR_KUNIT_TESTING` namespace for cfg80211 test-visible symbols.
- Depends on cfg80211 channel-width validation and compatibility helpers implemented outside this assigned file set.

## Integration Points
- Built into the `cfg80211-tests` module via the tests Makefile.
- Provides regression coverage for code that decides whether two wireless channel definitions can coexist or be treated as compatible.

## Risks
- The test data is hand-encoded; incorrect center frequency math or puncturing masks could make a test assert the wrong behavior.
- Coverage is focused on selected 6 GHz cases and does not exhaust all bands or channel widths.

## Test/Build Signals
- Build requires `CONFIG_CFG80211_KUNIT_TEST`.
- Runtime KUnit suite name is `cfg80211-chandef-compat`; failures point to channel validation or compatibility regressions.
