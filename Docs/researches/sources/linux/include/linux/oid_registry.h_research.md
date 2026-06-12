# Research: sources/linux/include/linux/oid_registry.h

## Purpose
Defines the kernel's object identifier registry enum and lookup/parse/format APIs for ASN.1 OIDs used by crypto, key, and certificate code.

## Important APIs/data structures
`enum OID` lists known OIDs such as digest algorithms, public-key algorithms, X.509 extensions, PKCS/CMS identifiers, and integrity/security module identifiers. APIs are `look_up_OID`, `parse_OID`, and `sprint_oid`.

## Control flow
ASN.1 DER object identifier bytes are parsed or looked up against the enum registry; callers then switch on the enum or format unknown/known OIDs into text.

## Dependencies
Depends on standard size types and the generated/static registry implementation that maps DER encodings to enum values.

## Integration points
Integrates ASN.1 parsers, X.509/PKCS#7/CMS handling, public-key crypto selection, and keyring trust decisions.

## Risks
OID enum values are semantic contracts; duplicate, missing, or misparsed OIDs can select the wrong algorithm or reject valid certificates.

## Test/build signals
Build signals are enum users compiling against registry names. Runtime signals include certificates resolving expected signature/hash OIDs and unknown OIDs returning safe fallback values.
