# Research: sources/linux/crypto/asymmetric_keys/mscode_parser.c

## Purpose
Parses the Microsoft Authenticode `SpcIndirectDataContent` payload embedded inside PKCS#7-signed PE files and extracts the digest algorithm and digest bytes used for PE image verification.

## Important APIs/data structures
- `mscode_parse()`: entry point that invokes the generated ASN.1 decoder.
- `mscode_note_content_type()`: accepts only the expected Microsoft content OIDs.
- `mscode_note_digest_algo()`: maps ASN.1 OIDs to kernel hash algorithm names such as `sha256` or `sha3-512`.
- `mscode_note_digest()`: copies the digest blob into `struct pefile_context`.
- Shared state lives in `struct pefile_context` from `verify_pefile.h`.

## Control flow
- The caller passes a `pefile_context`, content pointer, content size, and ASN.1 header length.
- `mscode_parse()` adjusts the range to include the ASN.1 wrapper and runs `asn1_ber_decoder(&mscode_decoder, ...)`.
- Decoder callbacks validate the content type, resolve the digest algorithm string, and store a heap copy of the expected digest.

## Dependencies
- Generated decoder definitions from `mscode.asn1.h`.
- OID lookup helpers from `<linux/oid_registry.h>`.
- PE verification state from `verify_pefile.h`.

## Integration points
- Called as the content callback in `verify_pefile_signature()` through `verify_pkcs7_signature(..., mscode_parse, &ctx)`.
- Supplies the digest metadata that `verify_pefile.c` later compares against a recomputed PE-image digest.

## Risks
- OID acceptance is intentionally permissive for one historical `pesign` bug; that compatibility rule affects trust parsing.
- Unsupported or unknown digest OIDs convert into `-ENOPKG` or `-EBADMSG`, which can block signature verification even if the outer PKCS#7 parses.
- The digest blob is heap-copied and must be released by the PE verifier.

## Test/build signals
- Build signal: compiled into `verify_signed_pefile.o` when signed PE verification is enabled.
- Runtime signal: parser behavior depends on generated ASN.1 decoder callbacks rather than handwritten traversal.
- No local selftests are included.
