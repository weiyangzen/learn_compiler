# Research: sources/linux/crypto/asymmetric_keys/asymmetric_keys.h

## Purpose
Provides internal declarations shared across the asymmetric-key implementation files in this directory.

## Important APIs/data structures
- Declares `asymmetric_key_hex_to_key_id()` and `__asymmetric_key_hex_to_key_id()` for converting textual key identifiers into `struct asymmetric_key_id`.
- Declares `asymmetric_key_eds_op()` as the subtype-dispatched encrypt/decrypt/sign helper used by the key type.
- Pulls in `<keys/asymmetric-type.h>`, which supplies the public asymmetric-key structures.

## Control flow
- No executable logic exists here.
- Callers include this header to share helpers that are implemented in `asymmetric_type.c` and consumed by files such as `restrict.c` and `signature.c`.

## Dependencies
- Depends on the keyring asymmetric type definitions.
- Exists purely as an internal bridge within the `asymmetric_keys` directory.

## Integration points
- `restrict.c` uses the key-ID conversion helper for `ca_keys=` parsing.
- The key type dispatch path uses `asymmetric_key_eds_op()` through the base asymmetric key type implementation.

## Risks
- Minimal standalone risk; the main concern is that declarations stay in sync with implementations across compilation units.

## Test/build signals
- Build signal: header-only dependency for multiple asymmetric-key source files.
- No runtime or selftest logic is present.
