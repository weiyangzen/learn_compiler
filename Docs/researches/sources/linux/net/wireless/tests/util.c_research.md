# Research: sources/linux/net/wireless/tests/util.c

## Purpose
`util.c` implements a reusable KUnit resource for creating and freeing a minimal configurable cfg80211 wiphy in wireless tests.

## Important APIs/Data Structures
- `t_wiphy_init()` allocates `struct cfg80211_ops`, creates a named wiphy with private `struct t_wiphy_priv`, initializes 2 GHz channels, and stores the wiphy in the KUnit resource.
- `t_wiphy_exit()` frees the wiphy and associated ops allocation.
- `struct t_wiphy_priv` is declared in `util.h` and stores test context, ops pointer, supported band, and channel array.

## Control Flow
- On resource allocation, `t_wiphy_init()` gets the current KUnit test, allocates ops, calls `wiphy_new_nm()`, initializes private state, copies static 2 GHz channel definitions, wires `wiphy->bands[NL80211_BAND_2GHZ]`, and returns success.
- On cleanup, `t_wiphy_exit()` retrieves private state, frees the wiphy with `wiphy_free()`, then frees ops.

## Dependencies
- Includes cfg80211, KUnit, KUnit test-bug helpers, and local `util.h`.
- Uses kernel allocation wrappers and cfg80211 wiphy allocation/free APIs.

## Integration Points
- Used by tests through the `T_WIPHY(test, ctx)` macro in `util.h`.
- Supports `tests/scan.c` by providing a wiphy with 2 GHz channels and mutable cfg80211 ops.

## Risks
- The fixture currently initializes only 2 GHz channels; tests needing 5/6 GHz support must extend it deliberately.
- Cleanup does not assert full internal wiphy state cleanup, so tests may need their own checks for leaked BSS or pending state.
- If `wiphy_new_nm()` or private layout changes, this fixture must stay aligned with cfg80211 expectations.

## Test/Build Signals
- Built as part of `cfg80211-tests` with `CONFIG_CFG80211_KUNIT_TEST`.
- Successful users of `T_WIPHY()` indicate the fixture can allocate, configure, and clean up a test wiphy resource.
