# Research: sources/linux/include/linux/asn1_encoder.h

## Purpose
This header declares helper functions for encoding common ASN.1 values into caller-provided buffers.

## Important APIs and Data Structures
`asn1_oid_len(oid)` computes OID element count for static `u32` arrays. Encoding APIs include `asn1_encode_integer()`, `asn1_encode_oid()`, `asn1_encode_tag()`, `asn1_encode_octet_string()`, `asn1_encode_sequence()`, and `asn1_encode_boolean()`. Each function accepts a current output pointer and an end pointer to bound writes.

## Control Flow
Callers chain encoders by passing the returned pointer from one call to the next. Each encoder writes tag, length, and value bytes for its type, stopping or failing according to implementation behavior when `end_data` would be exceeded.

## Dependencies
It includes `linux/types.h`, `linux/asn1.h`, and `linux/asn1_ber_bytecode.h`. The declarations use fixed-width integer types and ASN.1 tag definitions.

## Integration Points
The helpers integrate with code that emits DER-like structures for keys, signatures, authentication tokens, or firmware/protocol data requiring ASN.1 encoding.

## Risks
Callers must provide correct end bounds and check returned pointers. `asn1_oid_len()` is only safe for actual arrays, not pointers. Incorrect tag or length inputs can generate data rejected by strict DER consumers.

## Test and Build Signals
Build signals include users resolving encoder symbols. Runtime tests should compare encoded integers, OIDs, booleans, octet strings, tags, and sequences against known-good DER bytes and verify buffer-bound failures.
