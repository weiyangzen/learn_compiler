# Research: sources/linux/crypto/sm3.c

## Purpose
`sm3.c` registers the SM3 secure hash as a `shash` algorithm by adapting the lower-level SM3 library routines in `<crypto/sm3.h>` to the Linux crypto API’s synchronous hash contract.

## Important APIs And Data Structures
- `SM3_CTX(desc)`: local macro that casts `shash_desc_ctx(desc)` to `struct sm3_ctx`.
- Hash callbacks: `crypto_sm3_init()`, `crypto_sm3_update()`, `crypto_sm3_final()`, `crypto_sm3_digest()`.
- State transfer callbacks: `crypto_sm3_export_core()` and `crypto_sm3_import_core()`.
- `sm3_alg`: the single `struct shash_alg` registration descriptor for the algorithm names `sm3` and `sm3-lib`.

## Control Flow
The module exposes a conventional `shash` lifecycle. `crypto_sm3_init()` initializes the per-request `struct sm3_ctx`, `crypto_sm3_update()` feeds arbitrary-length input into the library update routine, and `crypto_sm3_final()` emits the digest. The one-shot path `crypto_sm3_digest()` bypasses request state accumulation and directly calls `sm3(data, len, out)`.

State export/import are explicit memcpy wrappers around `struct sm3_ctx`. Because the file registers `export_core` and `import_core`, callers can checkpoint and restore in-progress SM3 hashing through the generic `shash` import/export APIs.

Module init registers `sm3_alg` with `crypto_register_shash()`, and module exit unregisters it.

## Dependencies
- `crypto/internal/hash.h` for `shash` registration support.
- `<crypto/sm3.h>` for the actual SM3 state structure and compression/update/final primitives.
- Kernel module infrastructure for init/exit and alias publication.

## Integration Points
- Users allocate `"sm3"` or `"sm3-lib"` through the crypto hash API and get this implementation when it wins priority.
- The file relies on `shash.c` for descriptor handling, one-shot fallback semantics, and type registration.
- Any code that needs resumable SM3 hashing can use the exported core state with the generic `shash` import/export interfaces.

## Risks
- This file is intentionally thin, so correctness depends almost entirely on the library implementation in `<crypto/sm3.h>` and its companion source.
- Export/import use raw `struct sm3_ctx` memcpy. Any layout change to that state structure must remain self-contained and stable for in-kernel users of the exported state.
- The copyright line includes a future year (`2026`), which is not a functional issue but is a metadata oddity worth noting in provenance reviews.

## Test/Build Signals
- Build signals: successful registration depends on `struct sm3_ctx` fitting within `shash` descriptor limits enforced by the core.
- Runtime coverage should include streaming and one-shot digest equivalence plus export/import round trips.
- Module aliases `sm3` and `sm3-lib` are the discovery signals visible through the crypto API.
