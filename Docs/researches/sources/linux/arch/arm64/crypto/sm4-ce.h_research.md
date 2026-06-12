# Research: sources/linux/arch/arm64/crypto/sm4-ce.h

## Purpose
This header exposes a tiny shared API for SM4 Crypto Extension helpers that are used across multiple arm64 crypto translation units. It is intentionally narrow and covers only the routines that need cross-file visibility outside their defining assembly source.

## Important APIs/Data Structures
- Declares `sm4_ce_expand_key` for round-key generation.
- Declares `sm4_ce_crypt_block` for one-block encryption/decryption using a provided round-key schedule.
- Declares `sm4_ce_cbc_enc` for CBC encryption over a caller-specified block count.

## Control Flow
- The header contains no executable logic; it serves only as the ABI boundary between assembly implementations and C glue files.

## Dependencies
- Assumes the standard Linux SM4 types `u8` and `u32` are already in scope from including contexts.
- Backed by implementations in `sm4-ce-core.S`.

## Integration Points
- Included by `sm4-ce-ccm-glue.c` and `sm4-ce-gcm-glue.c`, which need shared low-level helpers without duplicating declarations.
- Keeps cross-module symbol use explicit instead of relying on ad hoc `asmlinkage` declarations everywhere.

## Risks
- The declarations are only a subset of the full assembly surface; callers that need more helpers must provide their own prototypes, so drift between declarations and implementations is still possible.
- Because this header omits `asmlinkage`, it assumes the normal arm64 C/assembly ABI and symbol names remain unchanged.

## Test/Build Signals
- Build validation comes from the consuming glue files linking successfully against `sm4-ce-core.S`.
- There is no standalone runtime signal; correctness is inherited from the algorithms that use these helpers.
