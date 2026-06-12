# Research: sources/linux/net/core/net_test.c

## Purpose

`net_test.c` provides KUnit tests for selected networking core helpers. It currently covers skb GSO segmentation behavior across linear, page-frag, frag-list, partial-GSO, and GSO-by-frags cases, plus IP tunnel flag bitmap compatibility with legacy `__be16` flags.

## Important APIs/Data Structures

- `struct gso_test_case` describes input skb layout and expected segment payload lengths.
- `cases[]` enumerates GSO scenarios such as `no_gso`, `linear`, `frags`, `frag_list_non_uniform`, and `gso_by_frags`.
- `gso_test_func()` builds synthetic skbs and validates `skb_segment()` output.
- `struct ip_tunnel_flags_test` describes source bitmap bits, expected compatibility, expected `__be16` value, and expected round-trip bitmap bits.
- `ip_tunnel_flags_test_run()` validates `ip_tunnel_flags_is_be16_compat()`, `ip_tunnel_flags_to_be16()`, and `ip_tunnel_flags_from_be16()`.
- `net_test_cases` and `net_test_suite` register the `"net_core"` KUnit suite.

## Control Flow

For each GSO parameter, the test allocates backing pages, builds an skb with a fixed MAC header and chosen payload layout, configures GSO metadata, optionally attaches page frags or frag-list skbs, then calls `skb_segment()`. It walks the returned segment list, checking lengths, header placement, header contents, and the `segs->prev` last-segment pointer before consuming all skbs.

For each IP tunnel flag parameter, the test builds source and expected bitmaps, checks whether the source is compatible with legacy 16-bit tunnel flags, checks the converted big-endian value, converts back, and compares the output bitmap.

## Dependencies

The file depends on KUnit, skbuff allocation/segmentation APIs, page allocation, netdevice feature flags, Ethernet protocol constants, and IP tunnel flag helpers from `net/ip_tunnels.h`.

## Integration Points

The tests exercise core skb segmentation behavior used by network drivers and protocol stacks, and tunnel flag helpers used by tunnel implementations. The module metadata identifies it as GPL and describes it as KUnit tests for networking core.

## Risks

The GSO tests construct low-level skb state manually, so changes in skb invariants can require test updates even when production behavior is correct. The non-uniform frag-list case explicitly disables scatter-gather due to a noted BUG_ON risk. GSO-by-frags depends on special `GSO_BY_FRAGS` semantics. IP tunnel compatibility tests encode endian-specific legacy behavior and can fail on architecture-sensitive changes.

## Test/Build Signals

KUnit registration through `kunit_test_suite(net_test_suite)` is the main test signal. Running the `"net_core"` suite should execute the parameterized GSO and tunnel flag cases. Build coverage requires KUnit and the networking helpers referenced by the tests.
