# Research: sources/linux/fs/smb/server/crypto_ctx.c

## Purpose
This file implements a small pool of reusable AEAD crypto contexts for SMB3 encryption and decryption. It avoids allocating GCM/CCM transforms for every message while bounding idle contexts around online CPU count.

## Important APIs/Data Structures
The internal `struct crypto_ctx_list` tracks a spinlock, available context count, idle context list, and waitqueue. Public APIs are `ksmbd_crypto_create()`, `ksmbd_crypto_destroy()`, `ksmbd_crypto_ctx_find_gcm()`, `ksmbd_crypto_ctx_find_ccm()`, and `ksmbd_release_crypto_ctx()`. Each `struct ksmbd_crypto_ctx` owns AEAD transform pointers indexed by IDs from `crypto_ctx.h`.

## Control Flow
Creation initializes the pool and seeds one idle context. Lookup removes an idle context if available; otherwise it may allocate a new one while under the CPU-count limit, or wait for an idle context. The GCM/CCM find functions lazily allocate the requested AEAD transform in the selected context. Release returns contexts to the idle list when within the CPU-count bound, wakes waiters, or frees excess contexts. Destroy frees all idle contexts.

## Dependencies
The file depends on the kernel crypto AEAD API, spinlocks, lists, waitqueues, CPU-count helpers, allocation wrappers from `glob.h`, and `crypto_ctx.h` IDs/macros.

## Integration Points
`auth.c` uses this pool from `ksmbd_crypt_message()` to obtain AES-GCM or AES-CCM transforms for SMB3 transform headers. Server init/exit paths are expected to call create/destroy.

## Risks
The pool waits when allocation fails or the pool is saturated, so callers must be in sleepable context. `ksmbd_crypto_destroy()` only walks idle contexts; active contexts must already have been released during shutdown. The enum starts at 16, making the array sparse but intentionally indexed by enum constants.

## Test/Build Signals
Build signals require `CRYPTO_GCM`, `CRYPTO_CCM`, and AEAD support selected by Kconfig. Runtime signals include encrypted SMB3 traffic under parallel load, context reuse without leaks, allocation failure handling, and clean module unload after all contexts are idle.
