# Research: sources/linux/crypto/arc4.c

## Purpose
Wraps the ARC4 stream cipher core in the Linux `lskcipher` interface and exposes it as the generic `arc4` implementation, while explicitly warning that `ecb(arc4)` usage is obsolete.

## Important APIs/data structures
- `crypto_arc4_setkey()`: copies the key into the per-transform `struct arc4_ctx`.
- `crypto_arc4_crypt()`: performs in-place or out-of-place keystream XOR through `arc4_crypt()`.
- `crypto_arc4_init()`: emits a ratelimited warning about obsolete ARC4 usage.
- `static struct lskcipher_alg arc4_alg`: algorithm descriptor with state size, key size bounds, and encrypt/decrypt hooks.

## Control flow
- Module init registers the lskcipher algorithm with `crypto_register_lskcipher()`.
- `setkey` stores the base ARC4 state using `arc4_setkey()`.
- Each encrypt/decrypt call snapshots the transform state into `siv` when `CRYPTO_LSKCIPHER_FLAG_CONT` is not set, then runs `arc4_crypt()` on the working state.
- Module exit unregisters the algorithm.

## Dependencies
- ARC4 primitive helpers from `<crypto/arc4.h>`.
- `lskcipher` internals from `<crypto/internal/skcipher.h>`.
- Task context for the deprecation warning via `<linux/sched.h>`.

## Integration points
- Exported as `arc4` / `arc4-generic` and aliased as `ecb(arc4)`.
- Intended for existing kernel consumers still using the legacy stream-cipher compatibility interface.

## Risks
- ARC4 is obsolete cryptographically; the file itself warns callers at init time.
- Stateful streaming depends on correct `siv` handling and `CRYPTO_LSKCIPHER_FLAG_CONT` use by callers.
- The implementation does not add modern misuse resistance; it is only a wrapper around the legacy primitive.

## Test/build signals
- Build signal: simple loadable module with explicit register/unregister hooks.
- Runtime signal: `pr_warn_ratelimited()` warns whenever a transform is initialized.
- No local tests are embedded in this file.
