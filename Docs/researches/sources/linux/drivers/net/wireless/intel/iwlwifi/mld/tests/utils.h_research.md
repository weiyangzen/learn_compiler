# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tests/utils.h

## Purpose
`tests/utils.h` declares the shared KUnit fixture API and static channel definitions for MLD tests. It gives test files a compact way to create VIFs, links, stations, associations, packets, information elements, and channel contexts.

## Important APIs/Data Structures
`struct iwl_mld_kunit_link` pairs a channel definition with a link ID. Allocation macros `KUNIT_ALLOC_AND_ASSERT_SIZE` and `KUNIT_ALLOC_AND_ASSERT` wrap `kunit_kzalloc()` plus non-null assertions. Static channels and `CHANDEF_LIST` define representative 2.4 GHz, 5 GHz, and 6 GHz channel widths including 20/40/80/160/320 MHz cases. Declared helpers mirror implementations in `utils.c`.

## Control Flow
The header itself has no runtime flow. Tests include it, call `iwlmld_kunit_test_init()` as suite init when they need a fake MLD instance, then use helper constructors to assemble the state required by each case.

## Dependencies
It depends on mac80211, KUnit test-bug assertions, cfg80211 channel definitions, and forward declarations for MLD and RX packet types.

## Integration Points
This header is included by `agg.c`, `rx.c`, `link.c`, `link-selection.c`, and `utils.c`. Its channel definitions are directly used by link-selection and missed-beacon tests.

## Risks
The static channel definitions use frequency as `hw_value`, which is acceptable for tests but may not model production channel numbering everywhere. Adding new helpers or channel definitions requires keeping the validation suite and fixture implementation in sync.

## Test/Build Signals
Successful compilation proves all helper prototypes match implementations. `utils.c` registers a KUnit suite that validates every `CHANDEF_LIST` entry with `cfg80211_chandef_valid()`.
