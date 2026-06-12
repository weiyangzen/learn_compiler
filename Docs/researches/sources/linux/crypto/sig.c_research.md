# Research: sources/linux/crypto/sig.c

## Purpose
`sig.c` implements the crypto API frontend for public-key signature algorithms. It defines the `sig` transform type, normalizes optional callbacks on registration, and exposes allocation and spawn helpers for signature algorithms and templates.

## Important APIs And Data Structures
- `struct crypto_sig` and `struct sig_alg`: the transform object and algorithm vtable for signature providers.
- Transform lifecycle helpers: `crypto_sig_init_tfm()` and `crypto_sig_exit_tfm()`.
- Registration APIs: `crypto_register_sig()`, `crypto_unregister_sig()`, `sig_register_instance()`.
- Allocation/spawn helpers: `crypto_alloc_sig()` and `crypto_grab_sig()`.
- `crypto_sig_type`: the `struct crypto_type` descriptor that binds `sig` transforms to the crypto core.
- Default handlers: `sig_default_sign()`, `sig_default_verify()`, `sig_default_set_key()`, `sig_default_size()`.

## Control Flow
Allocation through `crypto_alloc_sig()` routes through `crypto_sig_type`, which ensures `crypto_sig_init_tfm()` runs for each transform. That init hook installs a generic exit shim when the algorithm supplies `exit`, then delegates to the algorithm’s own `init` callback when present.

Registration is mediated by `sig_prepare_alg()`. It fills in missing optional operations for `sign`, `verify`, `set_priv_key`, `max_size`, and `digest_size`, but it refuses to register algorithms lacking `set_pub_key` or `key_size`. It also stamps the base algorithm with `CRYPTO_ALG_TYPE_SIG` and the correct frontend type before `crypto_register_sig()` publishes it.

Template instances follow the same preparation path via `sig_register_instance()`. Instance registration is refused if the template forgot to supply an instance `free` callback, because `crypto_sig_free_instance()` depends on that method to release template-owned resources.

## Dependencies
- `crypto/internal/sig.h` for the signature algorithm contract and spawn helpers.
- The generic crypto core for transform allocation and algorithm/instance registration.
- Optional procfs and crypto-user reporting hooks through `seq_file`, `cryptouser.h`, and netlink support.
- `"internal.h"` for shared internal crypto helpers used across the local crypto core sources.

## Integration Points
- Public-key signature drivers register `struct sig_alg` instances here rather than talking directly to the generic algorithm registry.
- Signature templates and wrappers use `crypto_grab_sig()` and `sig_register_instance()` to compose algorithms from other signature transforms.
- Crypto user interfaces inspect this type through `crypto_sig_show()` and `crypto_sig_report()`, both of which advertise the algorithm as `type: sig`.

## Risks
- The default `sign`, `verify`, and private-key callbacks return `-ENOSYS`, so a partially implemented algorithm can register successfully yet fail operationally if the missing path is exercised.
- `sig_prepare_alg()` requires `set_pub_key` and `key_size`, but does not validate semantic consistency between `key_size`, `max_size`, and `digest_size`; incorrect driver values will leak through as reporting and buffer-sizing bugs.
- Transform teardown assumes instance and algorithm `free`/`exit` hooks are correctly paired. Template authors forgetting `free` are rejected, but mismatched internal allocations are still possible.

## Test/Build Signals
- Build signals: registration should fail with `-EINVAL` when mandatory callbacks are missing.
- Runtime signals: `-ENOSYS` from defaulted operations indicates an incomplete algorithm path rather than core corruption.
- Coverage should include transform allocation, init/exit invocation, public/private key setup, successful register/unregister cycles, and template instance registration.
