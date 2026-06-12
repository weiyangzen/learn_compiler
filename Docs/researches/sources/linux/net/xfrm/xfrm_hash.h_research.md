# Research: sources/linux/net/xfrm/xfrm_hash.h

## Purpose
`xfrm_hash.h` defines inline hashing helpers used by XFRM state and policy tables. It hashes IPv4/IPv6 addresses, address pairs, prefixes, SPIs, sequence numbers, indexes, and selectors into caller-provided masks.

## Important APIs/data structures
- Address helpers: `__xfrm4_addr_hash()`, `__xfrm6_addr_hash()`, and address-pair variants.
- Prefix helpers: `__bits2mask32()`, `__xfrm4_dpref_spref_hash()`, `__xfrm6_pref_hash()`, and `__xfrm6_dpref_spref_hash()`.
- Table key helpers: `__xfrm_dst_hash()`, `__xfrm_src_hash()`, `__xfrm_spi_hash()`, `__xfrm_seq_hash()`, `__idx_hash()`, `__sel_hash()`, and `__addr_hash()`.
- Allocation declarations: `xfrm_hash_alloc()` and `xfrm_hash_free()`.

## Control flow
Callers supply addresses, family, selectors, prefixes, request IDs, SPIs, sequence numbers, or indexes. The helpers mix relevant fields with simple arithmetic, XOR, and `jhash` variants, then mask the result with `hmask`. `__sel_hash()` returns `hmask + 1` as a sentinel when selector prefixes are too broad for the requested hash granularity.

## Dependencies
The header depends on XFRM address and selector types, socket address family constants, and Jenkins hash helpers.

## Integration points
State and policy lookup code includes this header to choose buckets for destination/source lookup, SPI lookup, replay/sequence tables, and selector-based policy lookup. The hash allocation declarations connect to `xfrm_hash.c`.

## Risks
Hash behavior is part of performance-sensitive lookup paths. Family handling must match caller table semantics, and prefix length validation in selector hashing must remain consistent with policy table resizing. Endianness conversions are explicit and should not be removed casually.

## Test/build signals
Build signals are inline use by XFRM state/policy code. Runtime signals include stable policy/state lookup after table resize, no out-of-range buckets except the documented selector sentinel, and acceptable distribution for IPv4, IPv6, SPI, and prefix-heavy workloads.
