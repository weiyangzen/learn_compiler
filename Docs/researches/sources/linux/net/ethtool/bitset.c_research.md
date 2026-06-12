# Research: sources/linux/net/ethtool/bitset.c

## Purpose
This file implements ethtool netlink bitset encoding, decoding, size estimation, and update helpers. It supports both compact bitmap attributes and verbose per-bit lists, and bridges kernel bitmaps represented as `u32[]` or `unsigned long[]`.

## Important APIs and Data Structures
Exported helpers include `ethnl_bitset_is_compact()`, `ethnl_bitset32_size()`, `ethnl_put_bitset32()`, `ethnl_update_bitset32()`, `ethnl_parse_bitset()`, `ethnl_bitset_size()`, `ethnl_put_bitset()`, and `ethnl_update_bitset()`. Netlink policies `bitset_policy` and `bit_policy` validate the nested attributes. Core helper concepts are value/mask pairs, `ETHTOOL_A_BITSET_NOMASK` list semantics, `ethnl_string_array_t` bit-name arrays, and endian-specific conversion wrappers.

## Control Flow
Reply generation first calls a size helper, then `ethnl_put_bitset32()` or `ethnl_put_bitset()`. Compact output emits size plus raw value and optional mask arrays; verbose output emits a nest of bit entries with index, optional name, and optional value flag. Set handling parses the nest, decides compact versus verbose, validates sizes and out-of-kernel-range bits, then applies requested changes into a destination bitmap while tracking whether anything changed. `ethnl_parse_bitset()` computes separate value and mask bitmaps for callers that need deferred application. On 64-bit big-endian builds, unsigned-long bitmap wrappers allocate or use small local `u32` arrays before calling the `32` implementation.

## Dependencies
The file depends on `linux/ethtool_netlink.h`, bitmap helpers, netlink attribute APIs, extack error reporting, and ethtool string tables supplied by callers. It is used heavily by feature, debug, EEE, FEC, WOL, and other ethtool netlink handlers.

## Integration Points
Request handlers use these helpers to expose bitsets consistently across compact and verbose user-space formats. Name validation binds user-visible strings to kernel bit indices. The endian wrapper layer is an ABI integration point because netlink bitmaps are always arrays of 32-bit words.

## Risks
Boundary handling is the main risk: bit counts, partial final words, and requests larger than the kernel bitmap must be checked without allowing modification beyond supported bits. Verbose parsing must reject index/name mismatches. `NOMASK` semantics replace the full bitmap, so accidental use can clear omitted bits. Big-endian conversion must stay correct for `unsigned long` layout differences.

## Test and Build Signals
Build coverage comes through `ethtool_nl.o` when `CONFIG_ETHTOOL_NETLINK=y`. Runtime signals include successful compact and verbose `ethtool --json`/netlink operations, extack messages for invalid bit names or sizes, and feature/debug/FEC/EEE set operations correctly reporting no-op versus modified updates.
