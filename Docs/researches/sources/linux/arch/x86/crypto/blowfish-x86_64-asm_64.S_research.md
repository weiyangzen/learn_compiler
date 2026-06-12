# Research: sources/linux/arch/x86/crypto/blowfish-x86_64-asm_64.S

## Purpose
This assembly file implements x86-64 Blowfish block operations in both scalar and four-block parallel forms. It supplies the low-level encrypt/decrypt primitives used by the Blowfish glue module for cipher, ECB, and CBC modes.

## Important APIs/Data Structures
- Public symbols: `blowfish_enc_blk`, `blowfish_dec_blk`, `blowfish_enc_blk_4way`, `__blowfish_dec_blk_4way`.
- The expected Blowfish context layout is encoded through offsets `p`, `s0`, `s1`, `s2`, and `s3`.
- Macro families: scalar `F`, `round_enc`, `round_dec`, and four-block `F4`, `round_enc4`, `round_dec4`.
- `__blowfish_dec_blk_4way` takes a `cbc` boolean to optionally XOR decrypted output with prior ciphertext blocks.

## Control Flow
- Scalar encrypt/decrypt read one 64-bit block in big-endian word order, execute the 16 Feistel rounds with forward or reverse P-array traversal, then store the result back in big-endian form.
- The 4-way encrypt path loads four blocks, preloads round keys, runs eight double-round macros, and writes four outputs.
- The 4-way decrypt path mirrors the reverse round order and conditionally performs CBC XOR after decryption if the `cbc` flag is set.
- Register-save/restore logic preserves callee-saved state manually because the code uses `%r12` and `%rbx`.

## Dependencies
- Includes only `linux/linkage.h`; the rest of the contract is implicit in the Blowfish context layout from kernel crypto headers.
- Depends on the C glue to provide correct mode semantics and to choose scalar versus 4-way operation.

## Integration Points
- `blowfish_glue.c` calls the scalar encrypt/decrypt symbols for the single-block cipher API and mixes scalar plus 4-way functions for skcipher modes.
- CBC decryption integration relies on the glue passing the source ciphertext window expected by `__blowfish_dec_blk_4way`.

## Risks
- The file hardcodes context offsets, so any upstream Blowfish context layout change would break it.
- Endianness handling is interleaved with round logic using `rorq` and `bswapq`; subtle mistakes here would be hard to diagnose.
- The CBC-specialized decrypt entry point is internal by convention only; misuse with an unexpected source layout would corrupt the chain.

## Test/Build Signals
- Public symbol names match the declarations and uses in `blowfish_glue.c`.
- Presence of both scalar and 4-way routines is a clear signal that the glue is expected to mix widths rather than rely on a single vector-only path.
- The file is self-contained enough that unresolved-symbol failures mainly indicate ABI drift in the Blowfish context definition.
