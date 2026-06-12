# Research: sources/linux/drivers/crypto/caam/key_gen.h

## Purpose
This header defines the public helpers and small support types for CAAM split-key generation.

## Important APIs/Data Structures
- `split_key_len(u32 hash)`: returns the MDHA split-key length for a hash selector.
- `split_key_pad_len(u32 hash)`: returns the 16-byte-aligned padded split-key length.
- `struct split_key_result`: completion and error holder for asynchronous JR completion.
- Prototypes for `split_key_done()` and `gen_split_key()`.

## Control Flow
The only runtime logic here is in the two inline size calculators. They decode the hash subtype bits and return the corresponding split-key size, then round up for padding where required.

## Dependencies
- Requires CAAM descriptor/algorithm constants and completion types from includers.

## Integration Points
- Included by `key_gen.c` and CAAM algorithm code that prepares HMAC split-key operations.
- Uses `struct alginfo` from `desc_constr.h` in the `gen_split_key()` prototype.

## Risks
- The inline index calculation assumes callers pass MDHA-compatible `OP_ALG_ALGSEL_*` values.

## Test/Build Signals
- Compile-time utility header; behavior is exercised indirectly through split-key generation callers.
