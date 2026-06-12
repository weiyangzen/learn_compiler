# Research: sources/linux/crypto/shash.c

## Purpose
`shash.c` implements the synchronous hash (`shash`) frontend for the Linux crypto API. It provides the common execution wrappers for keyed and unkeyed hash algorithms, manages descriptor/state import-export behavior, and registers the `CRYPTO_ALG_TYPE_SHASH` type used by concrete hash drivers.

## Important APIs And Data Structures
- `struct shash_desc`, `struct crypto_shash`, and `struct shash_alg`: the request descriptor, transform instance, and algorithm contract that every synchronous hash driver plugs into.
- Execution helpers: `crypto_shash_setkey()`, `crypto_shash_init()`, `crypto_shash_finup()`, `crypto_shash_digest()`, `crypto_shash_tfm_digest()`.
- State helpers: `crypto_shash_export_core()`, `crypto_shash_export()`, `crypto_shash_import_core()`, `crypto_shash_import()`.
- Registration and lookup APIs: `crypto_alloc_shash()`, `crypto_has_shash()`, `crypto_register_shash()`, `crypto_register_shashes()`, `shash_register_instance()`, `crypto_grab_shash()`.
- `crypto_shash_type`: the `struct crypto_type` descriptor that binds transform init/free/report/show behavior to this frontend.
- Flag-sensitive helpers: `crypto_shash_block_only()`, `crypto_shash_final_nonzero()`, `crypto_shash_finup_max()`, and `shash_set_needkey()`.

## Control Flow
Transform setup starts in `crypto_shash_init_tfm()`, which marks transforms as needing a key when the algorithm requires one, installs an exit hook when `exit_tfm` exists, and delegates any driver-specific transform initialization. Allocation paths such as `crypto_alloc_shash()` use `crypto_shash_type` so these hooks are applied automatically.

Request execution follows the usual `init -> update/finup -> final` or one-shot `digest` shape, but the wrappers add generic policy. `crypto_shash_init()` rejects unkeyed use with `-ENOKEY`. `crypto_shash_finup()` has a special path for `CRYPTO_AHASH_ALG_BLOCK_ONLY` algorithms: it keeps a private partial-block buffer in the descriptor tail, tracks buffered length in the last byte, respects `FINAL_NONZERO` and `FINUP_MAX` semantics, and only calls the algorithm once enough data is assembled. Sensitive descriptor state is zeroed after `finup` and `digest` through `crypto_shash_op_and_zero()`.

State serialization flows through `__crypto_shash_export()` and `__crypto_shash_import()`. For normal algorithms they either call driver callbacks or fall back to memcpy of the descriptor context. For block-only algorithms, `crypto_shash_export()` and `crypto_shash_import()` also copy the trailing partial-block buffer and length byte around the algorithm-defined state area and validate the imported partial length against overflow.

Algorithm registration passes through `shash_prepare_alg()`. That routine validates state/export pairing, applies hash-common checks, installs default `finup`, `digest`, and `setkey` handlers when omitted, expands descriptor/state sizes for block-only algorithms, and computes `cra_reqsize`. Only after that does `crypto_register_shash()` publish the algorithm.

## Dependencies
- Internal hash contracts from `"hash.h"` and the wider crypto core (`crypto_register_alg()`, `crypto_alloc_tfm()`, `crypto_register_instance()`).
- Scatterwalk helpers for block-buffer handling and state copying.
- Netlink/procfs reporting support through `linux/cryptouser.h`, `seq_file`, and `netlink`.
- Crypto-core flags and limits such as `CRYPTO_TFM_NEED_KEY`, `HASH_MAX_DESCSIZE`, and `HASH_MAX_STATESIZE`.

## Integration Points
- Concrete hash drivers such as `sm3.c` and `streebog_generic.c` register their `struct shash_alg` definitions through this file’s exported registration helpers.
- Hash templates and wrappers use `crypto_grab_shash()` and `shash_register_instance()` to build higher-level algorithms on top of existing `shash` implementations.
- User-visible crypto enumeration relies on this file’s `show`/`report` hooks to expose hash metadata through procfs and crypto user netlink.

## Risks
- The block-only buffering contract is encoded by descriptor layout conventions rather than a standalone structure, so driver-provided `descsize`/`statesize` mistakes can corrupt buffered data or exported state.
- Import/export fallback behavior changes depending on whether callbacks are omitted, which makes partial implementations easy to misread. A driver that supplies only one of `import`/`export` is rejected.
- `crypto_clone_shash()` only supports some keyed algorithms. Drivers with `setkey` plus transform-local initialization must implement `clone_tfm` or cloning fails with `-ENOSYS`.
- `crypto_shash_finup()` assumes block-only drivers return a residual count conventionally; broken `update()` implementations can trigger incorrect buffer advancement.

## Test/Build Signals
- Build signals: `shash_prepare_alg()` enforces descriptor/state size bounds and block-only compile-time limits via `BUILD_BUG_ON`.
- Runtime signals: `-ENOKEY`, `-EOVERFLOW`, and `-EINVAL` from init/import/prepare paths are important regression markers.
- Integration coverage should include one-shot digest, streaming update+finup, export/import round trips, keyed hashes, and block-only algorithms that leave trailing partial data.
