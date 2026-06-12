# Research: sources/linux/net/6lowpan/nhc_ghc_ext_frag.c

## Purpose
This module registers the RFC7400 Generic Header Compression identifier for IPv6 Fragmentation Extension headers.

## Important APIs/data structures
- `LOWPAN_GHC_EXT_FRAG_ID_0` is `0xb4`; mask is `0xfe`.
- `ghc_ext_frag` targets `NEXTHDR_FRAGMENT` and has no compression callbacks.
- Module lifecycle is generated with `module_lowpan_nhc()`.

## Control flow
The descriptor is installed into the NHC table at module init and removed at module exit. The registry can match matching compressed IDs during uncompression, but the missing callback causes an unsupported result. Compression is not offered.

## Dependencies
It depends on `nhc.h`, the NHC framework, and IPv6 fragment next-header constants.

## Integration points
The file integrates with 6LoWPAN IPHC only through the central NHC table. It may conflict with the RFC6282 fragment descriptor because both use `NEXTHDR_FRAGMENT`.

## Risks
No actual RFC7400 fragment-extension codec exists in this file. Since the registry has a single slot per next-header value, module ordering can determine which placeholder owns the fragment entry.

## Test/build signals
Build verifies macro and module plumbing. Runtime tests should cover module registration, duplicate registration behavior, and receive of matching compressed IDs returning `-ENOTSUPP`.
