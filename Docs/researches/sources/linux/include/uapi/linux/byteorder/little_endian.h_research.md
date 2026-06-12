# Research: sources/linux/include/uapi/linux/byteorder/little_endian.h

## Purpose
This header supplies UAPI byte-order conversion macros for little-endian Linux targets. It maps CPU-to-little-endian conversions to identity operations and CPU-to-big-endian or network-order conversions to byte swaps.

## Important APIs/data structures
The macro API mirrors the big-endian header: `__constant_htonl`, `__constant_htons`, `__constant_ntohl`, `__constant_ntohs`, constant and runtime CPU-to-LE/BE conversions, LE/BE-to-CPU conversions, pointer forms, and in-place forms. It defines `__BYTE_ORDER` as `__LITTLE_ENDIAN`.

## Control flow
Macro expansion selects identity or `__swab*` operations. Pointer helpers dereference endian-tagged values and in-place helpers replace a pointed-to value with a converted version.

## Dependencies
It includes `linux/stddef.h`, `linux/types.h`, and `linux/swab.h`.

## Integration points
This is the common byteorder backend for UAPI consumers on x86, ARM little-endian, RISC-V, and other little-endian targets. It is used by protocol, filesystem, and device headers that annotate fields as `__le*` or `__be*`.

## Risks
Because little-endian conversions are identities, tests on only little-endian machines may miss missing `be` conversions until code runs on big-endian targets. The macro namespace is low-level and can conflict with custom byteorder wrappers if included carelessly.

## Test/build signals
Compile tests should ensure the macros work in constant expressions and pointer contexts. Cross-endian tests should compare serialized values against known byte sequences, especially for network-order helpers.
