# Research: sources/linux/crypto/hctr2.c

## Purpose
- Implements the HCTR2 length-preserving encryption mode as a skcipher template layered over a block cipher plus an `xctr(...)` stream transform.
- The file packages the HCTR2 construction for use in the kernel crypto API, including tweak hashing with POLYVAL, single-block permutation, and bulk-data processing through XCTR.

## Important APIs/Data Structures
- Important data is split between `struct hctr2_tfm_ctx` for the blockcipher, XCTR child, POLYVAL key, prehashed tweak-length states, and L value, and `struct hctr2_request_ctx` for the first block, derived XCTR IV, scatterlists, and either POLYVAL or child request state.
- Publicly visible behavior comes from `hctr2_setkey()`, `hctr2_encrypt()/decrypt()`, and the template registrations `hctr2_base` and `hctr2`, which instantiate algorithms named `hctr2(<cipher>)`.

## Control Flow
- Setkey programs both child transforms with the same key, derives `hbar` and `L` by encrypting zero and `0x01 || 0...`, prepares the POLYVAL key, and precomputes the two tweak-length hash prefixes used depending on whether the message has a partial final block.
- Each request copies the first block, hashes the tweak and bulk message, mixes the digest with the first block to form `MM`/`UU`, applies the block cipher to that block, derives the XCTR IV from `MM ^ UU ^ L`, runs XCTR over the remaining bytes, then re-hashes the output side to finish and write the transformed first block back.

## Dependencies
- Depends on `crypto/gf128hash.h` for POLYVAL, the internal cipher/skcipher spawn APIs, and `scatterwalk`/`sg_miter` helpers for block-splitting the caller SG lists.
- Template construction requires a valid `xctr(...)` skcipher whose underlying block cipher also exists separately and has 16-byte blocks; `hctr2_base` additionally accepts only `polyval`/`polyval-lib` as the second argument.

## Integration Points
- Registers as internal crypto templates rather than a fixed algorithm, so filesystems or other callers can request `hctr2(aes)` and get an instance composed from existing primitives.
- The implementation intentionally fixes the tweak size to 32 bytes, which is an integration choice geared toward Linux consumers such as fscrypt rather than fully general variable-length HCTR2 tweaks.

## Risks
- Correctness depends on subtle first-block versus bulk-data separation; a mistake in SG forwarding or digest recomputation would still produce output of the right length but break reversibility or authenticity of the mode construction.
- The file assumes callers provide at least one full block of input and exactly 32 bytes of tweak material, so misuse by higher layers will fail with `-EINVAL` rather than being adapted automatically.

## Test/Build Signals
- Build signals are successful registration of `hctr2_base` and `hctr2` templates and successful compilation against the internal POLYVAL/XCTR interfaces.
- There are no inline self-tests; validation relies on crypto test coverage for instantiated `hctr2(<cipher>)` algorithms and on consumers such as fscrypt exercising encrypt/decrypt symmetry.
