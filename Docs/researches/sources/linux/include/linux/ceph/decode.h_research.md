# Research: sources/linux/include/linux/ceph/decode.h

## Purpose
Provides inline encoding and decoding helpers for Ceph little-endian wire structures, including bounded decode/encode macros, string extraction, skip helpers, timestamp conversion, entity address encoding, and versioned struct blocks.

## Important APIs/Data Structures
- Primitive helpers: `ceph_decode_64/32/16/8`, `ceph_encode_64/32/16/8`, and copy variants.
- Safety macros: `ceph_decode_need`, `ceph_decode_*_safe`, `ceph_encode_*_safe`.
- `ceph_extract_encoded_string()` allocates a NUL-terminated copy from length-prefixed wire data.
- `ceph_decode_timespec64()` and `ceph_encode_timespec64()` convert `ceph_timespec`.
- Entity address helpers handle legacy, msgr2, and banner formats.
- `ceph_start_encoding()` and `ceph_start_decoding()` support versioned length-prefixed structs.

## Control Flow
Callers keep a mutable `void **p` cursor and an `end` pointer. Decode helpers advance the cursor after reading; safe variants jump to caller-provided error labels. Versioned decoding first validates compatibility and declared length, then permits fixed-field reads inside that range.

## Dependencies
Includes kernel error, allocation, time, and unaligned-access helpers plus `linux/ceph/types.h` for Ceph protocol types.

## Integration Points
Used by OSD map decoding, monitor map parsing, messenger address handling, and any code that serializes Ceph message fronts or map payloads.

## Risks
Unsafe helpers do no bounds checking. Safe macros rely on correct `bad` labels and consistent cursor types. `ceph_encode_string_safe()` checks only `n`, while `ceph_encode_string()` writes the length plus payload, so callers must ensure enough total space. Timestamps retain a year-2106 limit from 32-bit seconds.

## Test/Build Signals
Build signals are inline type errors. Runtime tests should cover truncated buffers, incompatible struct versions, string allocation failures, address round trips, and cursor advancement after successful and failed decodes.
