# Research: sources/linux/net/6lowpan/nhc.h

## Purpose
This header defines the 6LoWPAN NHC registration contract shared by the framework and individual next-header compression modules.

## Important APIs/data structures
- `struct lowpan_nhc` carries the handler name, IPv6 next-header number, uncompressed header length, encoded NHC ID/mask, and optional compress/uncompress callbacks.
- `LOWPAN_NHC()` builds a static `struct lowpan_nhc` descriptor with consistent field initialization.
- `module_lowpan_nhc()` creates module init/exit functions that register and unregister the descriptor.
- Public APIs include `lowpan_nhc_check_compression()`, `lowpan_nhc_do_compression()`, `lowpan_nhc_do_uncompression()`, `lowpan_nhc_add()`, and `lowpan_nhc_del()`.

## Control flow
Individual NHC source files include this header, define constants for NHC ID and mask, instantiate a descriptor with `LOWPAN_NHC()`, and attach module lifecycle using `module_lowpan_nhc()`. The central NHC framework then treats every handler through this uniform descriptor and callback interface.

## Dependencies
The header depends on skb, rbtree, module, 6LoWPAN, and IPv6 kernel headers. It assumes Linux module init/exit infrastructure and IPv6 next-header constants are available.

## Integration points
This is the compile-time coupling point between `nhc.c` and all `nhc_*.c` modules. It is also the API seen by the 6LoWPAN IPHC implementation that decides when to compress or uncompress a next header.

## Risks
Descriptor constants must be accurate because dispatch uses bit-mask matching on the compressed first byte. A descriptor with `NULL` callbacks can still register and will be recognized, but actual compression or uncompression returns unsupported or unavailable through `nhc.c`. The declared `lowpan_nhc_by_nexthdr()` and `lowpan_nhc_init()` are prototypes here but are not implemented in the listed source subset, so consumers must match the actual compiled tree.

## Test/build signals
Every NHC module should compile by using the macros without custom boilerplate. Build errors here usually surface across all NHC modules. Runtime registration can be checked through module load success and through compressed packet paths selecting the expected descriptor by next-header and NHC ID.
