# Research: sources/linux/net/wireless/tests/util.h

## Purpose
`util.h` declares shared cfg80211 KUnit test utilities: static 2 GHz test channels, a wiphy-private fixture structure, resource helpers, context access, and an sk_buff member-removal helper.

## Important APIs/Data Structures
- `CHAN2G(_freq)` initializes a 2 GHz `struct ieee80211_channel` with band, center frequency, and hardware value.
- `channels_2ghz[]` lists channels 1 through 14.
- `struct t_wiphy_priv` stores the current test pointer, allocated `cfg80211_ops`, arbitrary context, one supported band, and copied channel array.
- `T_WIPHY(test, ctx)` allocates a KUnit resource backed by `t_wiphy_init()`/`t_wiphy_exit()` and returns a configured `struct wiphy *`.
- `t_wiphy_ctx(wiphy)` retrieves caller context from wiphy private data.
- `t_skb_remove_member()` removes a field from the tail structure in an sk_buff by moving trailing bytes and trimming length.

## Control Flow
- The header’s macros run in test code. `T_WIPHY()` allocates a managed resource and asserts success. `t_skb_remove_member()` rewrites sk_buff contents in place for packed fixture construction.

## Dependencies
- Requires cfg80211 and KUnit types in includers.
- Function declarations are implemented in `util.c`.
- Uses offsetof/offsetofend and skb trimming/memory movement APIs through test compilation context.

## Integration Points
- Included by `tests/scan.c` and `tests/util.c`.
- Provides the common fixture that lets scan tests call cfg80211 APIs without constructing full registered hardware.

## Risks
- `channels_2ghz[]` is `static const` in the header, so each includer gets its own copy; acceptable for tests but not a shared object.
- `t_skb_remove_member()` assumes a specific packed structure is at the end of the skb and can corrupt test fixtures if used with the wrong type/member.
- The fixture is intentionally minimal and may not satisfy tests requiring registration, namespaces, or non-2 GHz bands.

## Test/Build Signals
- Compile-time use by KUnit tests verifies macro/type availability.
- Runtime signal is successful allocation through `T_WIPHY()` and correct context retrieval via `t_wiphy_ctx()`.
