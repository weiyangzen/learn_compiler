# Research: sources/linux/crypto/simd.c

## Purpose
`simd.c` provides shared helpers for wrapping internal AEAD implementations with a SIMD-aware compatibility layer. The wrapper publishes an asynchronous AEAD algorithm that executes directly when SIMD is usable and falls back to `cryptd` workqueue execution when SIMD cannot safely be used in the current context.

## Important APIs And Data Structures
- `struct simd_aead_alg`: owns the wrapper `struct aead_alg` plus the internal algorithm name used to allocate the child.
- `struct simd_aead_ctx`: per-transform context holding a `struct cryptd_aead *`.
- Wrapper operations: `simd_aead_setkey()`, `simd_aead_setauthsize()`, `simd_aead_encrypt()`, `simd_aead_decrypt()`.
- Lifecycle helpers: `simd_aead_init()`, `simd_aead_exit()`, `simd_aead_create_compat()`, `simd_aead_free()`.
- Registration APIs: `simd_register_aeads_compat()` and `simd_unregister_aeads()`.

## Control Flow
The entry point for users of this helper is `simd_register_aeads_compat()`. It first verifies that every internal algorithm name and driver name begins with `"__"`, then registers the internal AEADs, and finally creates a public wrapper for each one by stripping the `"__"` prefix from the exported names. If any wrapper creation fails, it unwinds both the wrappers and the already-registered internal algorithms through `simd_unregister_aeads()`.

Per-transform initialization happens in `simd_aead_init()`. It locates the owning `simd_aead_alg`, allocates a `cryptd` wrapper around the internal algorithm name, stores it in the context, and sets the request size large enough for either the synchronous child or the queued `cryptd` path plus an embedded `aead_request`.

Encryption and decryption copy the caller’s request into a subrequest stored in the request context, choose the target child transform, and then forward the call. The direct child from `cryptd_aead_child()` is used only when `crypto_simd_usable()` is true and the call is not an atomic context that would queue into `cryptd` anyway. Otherwise the `cryptd` base transform is used so execution is deferred safely.

## Dependencies
- `crypto/cryptd.h` for the deferred-execution fallback transform.
- `crypto/internal/aead.h` and `crypto/internal/simd.h` for AEAD internals and SIMD policy helpers.
- `asm/simd.h`, preemption, and atomic-context checks (`in_atomic()`) for execution-context decisions.
- The generic crypto registration layer for AEAD publication and teardown.

## Integration Points
- Architecture-specific or accelerated AEAD implementations can expose internal `"__name"` algorithms and use this helper to publish a safe public-facing wrapper automatically.
- The wrapper preserves inherited flags, block sizes, IV/auth/chunk sizes, and module ownership from the underlying implementation, so it fits into the normal AEAD allocation path without users knowing about `cryptd`.
- This file only handles AEADs; other algorithm classes need separate SIMD wrappers.

## Risks
- Naming is contractual: if internal algorithms are not prefixed with `"__"`, registration aborts with `-EINVAL`.
- The wrapper is always asynchronous (`CRYPTO_ALG_ASYNC`), so callers that explicitly require synchronous algorithms will not discover it.
- Request context sizing must stay synchronized with both the child and `cryptd` request requirements. Any mismatch will surface as memory corruption in request-local storage.
- If the internal algorithm is not available under the expected internal name, `cryptd_alloc_aead()` fails during transform init rather than registration.

## Test/Build Signals
- Build signals: successful compilation depends on `cryptd` and AEAD internals being available.
- Runtime signals: wrapper registration should unwind cleanly on partial failure; transform init should report `PTR_ERR` from `cryptd_alloc_aead()`.
- Useful regression coverage includes direct SIMD execution, forced `cryptd` fallback, atomic-context requests, and register/unregister unwind behavior.
