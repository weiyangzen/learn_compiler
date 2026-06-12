# Research: sources/linux/lib/asn1_encoder.c

## Purpose
`asn1_encoder.c` provides simple ASN.1 BER/DER/CER encoder primitives for constructing positive integers, object identifiers, context-specific tags, octet strings, sequences, and booleans into caller-provided buffers.

## Important APIs/Data Structures
- `asn1_encode_integer()` encodes nonnegative `s64` values as ASN.1 INTEGER.
- `asn1_encode_oid()` encodes an OID from a `u32` component array.
- `asn1_encode_tag()` wraps data with a context-specific constructed tag and supports a two-pass in-place recoding mode.
- `asn1_encode_octet_string()` emits OCTET STRING.
- `asn1_encode_sequence()` wraps data in a constructed SEQUENCE and supports two-pass in-place recoding.
- `asn1_encode_boolean()` emits a BOOLEAN value.
- Internal `asn1_encode_length()` emits short or long-form lengths up to three length bytes, with negative length used as a placeholder convention.
- All public helpers return the next write pointer or `ERR_PTR()` on failure, and propagate incoming `ERR_PTR()` values.

## Control Flow
Each encoder validates the input pointer and buffer space, writes the tag byte, encodes a length, copies or writes content, and returns the advanced pointer. Integer encoding skips leading zero bytes and prepends a zero byte when needed to keep a positive two's-complement sign. OID encoding combines the first two OID components and encodes later components as base-128 digits. Tag and sequence helpers can be called first with `NULL` content and `-1` length to reserve space, then called again with the returned pointer and real length to rewrite the header.

## Dependencies
- Includes `<linux/asn1_encoder.h>` for tag macros and ASN.1 constants.
- Uses `<linux/bug.h>` for `WARN()`, `<linux/string.h>` for `memcpy()`, error-pointer helpers, and module/export infrastructure.
- Built by the lib Makefile when `CONFIG_ASN1_ENCODER` is enabled.

## Integration Points
- Exported symbols are available to kernel code constructing ASN.1 structures, commonly around keys, signatures, or protocol blobs.
- Complements `asn1_decoder.c` but is independent and selected through `CONFIG_ASN1_ENCODER`.
- The pointer-return/error-pointer style lets callers chain encoder calls while preserving the first error.

## Risks
- The integer encoder only supports positive integers and returns `-EINVAL` for negative input.
- `asn1_encode_tag()` only supports short-form tag numbers up to 30.
- In-place recoding mode for tags and sequences is limited to lengths up to 127 by explicit warnings.
- OID input validation checks length count but not all semantic OID arc constraints, so callers must supply valid first arcs.
- The boolean encoder writes `1` for true rather than DER's conventional `0xff`; consumers expecting strict DER may care.

## Test/Build Signals
- Build signal: `CONFIG_ASN1_ENCODER` builds `asn1_encoder.o` and exports all public helpers.
- Positive tests should compare emitted bytes for small/large positive integers, zero, common OIDs, octet strings, sequences, context tags, and booleans.
- Negative tests should cover insufficient buffer space, negative integers, OIDs with fewer than two arcs or more than 32 arcs, tags above 30, and overlarge in-place recoding lengths.
- Integration signal: generated output can be parsed by `asn1_ber_decoder()` or external ASN.1 tooling for expected structures.

