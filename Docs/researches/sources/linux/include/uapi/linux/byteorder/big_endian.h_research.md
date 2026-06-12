# Research: sources/linux/include/uapi/linux/byteorder/big_endian.h

## Purpose
This header supplies UAPI byte-order conversion macros for big-endian Linux targets. It maps CPU-to-big-endian conversions to identity operations and CPU-to-little-endian conversions to byte swaps, then exposes pointer and in-situ variants.

## Important APIs/data structures
The API consists of macros such as `__constant_htonl`, `__constant_htons`, `__constant_ntohl`, `__constant_ntohs`, `__constant_cpu_to_le16/32/64`, `__constant_cpu_to_be16/32/64`, `__cpu_to_le16/32/64`, `__cpu_to_be16/32/64`, `__le*_to_cpu`, `__be*_to_cpu`, pointer forms, and in-place forms. It also defines `__BYTE_ORDER` as `__BIG_ENDIAN`.

## Control flow
There is no runtime flow beyond macro expansion. Constant macros fold at compile time; non-constant macros either return the value unchanged or call swap helpers depending on target endian direction.

## Dependencies
It includes `linux/stddef.h`, `linux/types.h`, and `linux/swab.h` for fixed-width endian-tagged types and swap helpers.

## Integration points
Any UAPI consumer that includes Linux byteorder facilities on a big-endian architecture relies on this file indirectly. It supports network-order helpers and disk/protocol structure encoding.

## Risks
The macros cast between endian-tagged types and native types; incorrect use can hide missing endian conversion. In-place macros mutate through pointers and require correctly typed storage. The header must stay symmetric with the little-endian counterpart.

## Test/build signals
Cross-compilation for a big-endian target is the main build signal. Tests should assert that big-endian conversions are identities, little-endian conversions swap bytes, and constant expressions remain usable in compile-time contexts.
