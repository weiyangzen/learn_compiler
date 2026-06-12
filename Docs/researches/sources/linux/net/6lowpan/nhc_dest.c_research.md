# Research: sources/linux/net/6lowpan/nhc_dest.c

## Purpose
This file registers the RFC6282 NHC identifier for IPv6 Destination Options headers. It advertises recognition of the compressed header ID but does not implement actual compression or uncompression callbacks.

## Important APIs/data structures
- `LOWPAN_NHC_DEST_ID_0` is `0xe6`; `LOWPAN_NHC_DEST_MASK_0` is `0xfe`.
- The `nhc_dest` descriptor names `NEXTHDR_DEST`, header length `0`, and `NULL` callbacks.
- `module_lowpan_nhc(nhc_dest)` supplies module init and exit registration.

## Control flow
On module load, the descriptor is inserted into the NHC registry by next-header value. During receive, `nhc.c` can match incoming bytes whose masked ID matches the descriptor, but because `uncompress` is `NULL`, it reports unsupported. During transmit, `lowpan_nhc_check_compression()` sees no compressor and treats this header as not compressible.

## Dependencies
The file depends only on `nhc.h` plus IPv6 constants made available through it. Registration depends on `lowpan_nhc_add()` and `lowpan_nhc_del()` from `nhc.c`.

## Integration points
The descriptor competes for the `NEXTHDR_DEST` registry slot with any other destination-header NHC module. It is visible to the IPHC next-header path through the central NHC table.

## Risks
Because callbacks are absent, loading the module can cause matching compressed destination-option NHC IDs to be recognized but rejected as not implemented. If an RFC7400 destination extension descriptor is also registered for `NEXTHDR_DEST`, only one can occupy the table.

## Test/build signals
Build is mostly macro expansion and module registration. Runtime evidence is module load success, `-ENOENT` for transmit compression checks, and `-ENOTSUPP` warnings if matching compressed packets arrive.
