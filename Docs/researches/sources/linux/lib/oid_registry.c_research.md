# Research: sources/linux/lib/oid_registry.c

## Purpose
`oid_registry.c` provides lookup, ASN.1 parsing, and string rendering helpers for registered object identifiers.

## Important APIs/Data Structures
- Generated registry data comes from included `oid_registry_data.c`.
- `look_up_OID()` hashes encoded OID bytes and binary-searches `oid_search_table`.
- `parse_OID()` validates an ASN.1 OID tag/length wrapper and returns an enum OID.
- `sprint_oid()` renders BER-encoded OID bytes as dotted decimal text.

## Control Flow
Lookup computes an 8-bit hash from the encoded bytes, then binary searches entries ordered by hash, encoded length, and reverse byte value. Parsing first verifies a minimum ASN.1 object identifier header and length consistency, then delegates to lookup on the payload. Rendering decodes the first byte into the first two OID arcs and decodes later base-128 variable-length arcs until the buffer ends.

## Dependencies
The file depends on ASN.1 tag constants, generated OID tables, kernel errno conventions, snprintf, and module/export infrastructure.

## Integration Points
Certificate, key, and ASN.1 consumers can use the exported GPL symbols to identify known OIDs or format unknown OID data for diagnostics.

## Risks
The lookup result depends on generated table ordering matching the binary-search assumptions. `parse_OID()` returns success even when lookup yields `OID__NR`, so callers must decide whether an unknown OID is acceptable. `sprint_oid()` writes `"(bad)"` on malformed input and can return `-ENOBUFS` if the caller under-sizes the buffer.

## Test/Build Signals
Build signals include successful inclusion of generated registry data. Tests should cover known OID lookup, unknown OIDs, invalid ASN.1 headers, truncated base-128 arcs, and output buffer exhaustion.

