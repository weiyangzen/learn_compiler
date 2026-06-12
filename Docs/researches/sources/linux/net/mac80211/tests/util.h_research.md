# Research: sources/linux/net/mac80211/tests/util.h

## Purpose
This header declares the shared KUnit fixture interface for mac80211 tests. It exposes the `struct t_sdata` fixture layout, a convenience allocation macro, and the resource init/exit functions implemented in `util.c`.

## Important APIs/Data Structures
`struct t_sdata` groups the synthetic test environment: an `ieee80211_sub_if_data *sdata`, a `struct wiphy *wiphy`, an embedded `struct ieee80211_local local`, an opaque `ctx`, and two embedded supported-band objects for 2.4 GHz and 5 GHz.

`T_SDATA(test)` wraps `kunit_alloc_resource()` with `t_sdata_init` and `t_sdata_exit`, asserts that allocation succeeded, and returns the initialized `struct t_sdata *`. The header also declares `int t_sdata_init(struct kunit_resource *resource, void *data)` and `void t_sdata_exit(struct kunit_resource *resource)`.

## Control Flow
The header itself contains no runtime control flow beyond the `T_SDATA(test)` macro expression. When invoked, the macro allocates a KUnit-managed resource, allowing KUnit to call `t_sdata_init()` during allocation and `t_sdata_exit()` when the test resource is released.

## Dependencies
The header includes `../ieee80211_i.h`, making the internal mac80211 types available to test code. Because the macro uses KUnit allocation and assertion APIs, consumers must include it from KUnit test context where `kunit_alloc_resource()` and `KUNIT_ASSERT_NOT_NULL()` are available.

## Integration Points
`T_SDATA(test)` is the intended integration point for tests that need a ready-made mac80211 sub-interface object. The fixture bridges KUnit resource management with internal mac80211 state, letting tests access `t_sdata->sdata`, `t_sdata->local`, and `t_sdata->wiphy` consistently.

## Risks
The macro assertion returns from the enclosing KUnit test on failure, so it is only suitable in KUnit test functions or compatible setup code. The fixture exposes internal structures directly, which is convenient for tests but couples test code to mac80211 internals. Future changes to `ieee80211_sub_if_data`, `ieee80211_local`, or supported-band initialization may require coordinated updates in `util.c` and this header.

## Test/Build Signals
A clean build confirms that the internal mac80211 types and KUnit APIs used by the fixture still match. Runtime signal comes from tests successfully invoking `T_SDATA(test)` and receiving a non-null fixture that is later released through the KUnit resource mechanism.
