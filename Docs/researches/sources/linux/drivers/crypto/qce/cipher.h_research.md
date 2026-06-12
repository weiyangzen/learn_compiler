# Research: sources/linux/drivers/crypto/qce/cipher.h

## Purpose
Defines shared context and request-context structures for QCE skcipher algorithms, plus the helper that maps a crypto transform back to its registered QCE algorithm template.

## Important APIs/Data Structures
- `struct qce_cipher_ctx`: stores encryption key material and an optional software fallback `crypto_skcipher`.
- `struct qce_cipher_reqctx`: per-request flags, IV pointer/size, SG counts and tables, crypt length, result SG, and tail-placed fallback request.
- `to_cipher_tmpl()`: converts a `crypto_skcipher` into its enclosing `struct qce_alg_template`.
- `extern const struct qce_algo_ops skcipher_ops`: exported ops table consumed by `core.c`.

## Control Flow
- `skcipher.c` populates `qce_cipher_ctx` during setkey/init and then fills `qce_cipher_reqctx` before submitting requests to the shared QCE queue.
- The request context’s SG table fields support synthesized destination chains that append the hardware result dump buffer after the payload buffers.

## Dependencies
- Includes `common.h` and `core.h`, and depends on Linux skcipher and scatterlist types.
- Shares constants such as `QCE_MAX_KEY_SIZE` with the implementation.

## Integration Points
- Used by `skcipher.c`, `common.c`, and `core.c` to hand flags and request metadata into register-programming and DMA setup code.
- The tail-placed fallback request is paired with request-size selection in `qce_skcipher_init_fallback()`.

## Risks
- Any change to field order, especially `fallback_req`, can break request memory sizing.
- The header itself is simple, but it encodes the assumption that result dumping is always appended via `result_sg`.

## Test/Build Signals
- Successful compile/link with `skcipher.c` validates the structure contract.
- Runtime signal is stable DMA mapping and IV update behavior after hardware completion.
