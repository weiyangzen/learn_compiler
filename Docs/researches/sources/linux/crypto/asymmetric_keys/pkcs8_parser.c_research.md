# Research: sources/linux/crypto/asymmetric_keys/pkcs8_parser.c

## Purpose
Parses PKCS#8 private-key blobs and instantiates them as asymmetric keys backed by the software public-key subtype.

## Important APIs/data structures
- `struct pkcs8_parse_context`: decoder state carrying the target `struct public_key`, last OID, algorithm OID, and raw key bytes.
- Decoder callbacks: `pkcs8_note_OID()`, `pkcs8_note_version()`, `pkcs8_note_algo()`, `pkcs8_note_key()`.
- `pkcs8_parse()`: runs the ASN.1 decoder and returns a populated private `struct public_key`.
- `pkcs8_key_preparse()`: asymmetric parser hook.
- `static struct asymmetric_key_parser pkcs8_key_parser`.

## Control flow
- `pkcs8_key_preparse()` calls `pkcs8_parse()` on the preparsed payload.
- `pkcs8_parse()` allocates a `public_key`, runs the generated `pkcs8_decoder`, copies the private key bytes, marks `key_is_private = true`, and returns the result.
- The preparse hook then fills `prep->payload` with `public_key_subtype`, the key object, and no auth payload or key IDs.
- Module init and exit register/unregister the parser with the base asymmetric key type.

## Dependencies
- Generated decoder from `pkcs8.asn1.h`.
- Asymmetric parser registration from `<keys/asymmetric-parser.h>`.
- Software public-key subtype from `public_key.c`.

## Integration points
- Plugged into `asymmetric_type.c`'s parser registry under the parser name `pkcs8`.
- Produces payloads that can later be queried, signed with, or used for decrypt operations through `public_key_subtype`.

## Risks
- The implementation only accepts `OID_rsaEncryption`; other PKCS#8 algorithms return `-ENOPKG`.
- No key IDs or descriptions are generated here, so higher-level key lookup semantics differ from X.509-backed keys.
- ASN.1 decode success does not imply broader policy acceptance; it only constructs the private key payload.

## Test/build signals
- Build signal: compiled when `CONFIG_PKCS8_PRIVATE_KEY_PARSER` is enabled.
- Runtime signal: parser registration under the name `pkcs8`.
- No local selftests are present.
