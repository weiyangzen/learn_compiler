# Research: sources/linux/drivers/crypto/padlock-sha.c

## Purpose
Provides VIA PadLock SHA1 and SHA256 acceleration using the PHE instructions, with fallback ahash transforms for multipart processing on older CPUs and special Nano-specific shash variants for hardware-supported updates.

## Important APIs/Data Structures
- `struct padlock_sha_ctx`: holds an ahash fallback transform.
- Descriptor context is aligned through `padlock_shash_desc_ctx()`.
- Core operations:
  - init: `padlock_sha1_init()`, `padlock_sha256_init()`
  - update/export/import: `padlock_sha_update()`, `padlock_sha_export()`, `padlock_sha_import()`
  - finalization: `padlock_sha1_finup()`, `padlock_sha256_finup()`, generic `padlock_sha_finup()`
  - Nano multi-update variants: `padlock_sha1_update_nano()`, `padlock_sha256_update_nano()`
  - transform lifecycle: `padlock_init_tfm()`, `padlock_exit_tfm()`

## Control Flow
- Module init checks `X86_FEATURE_PHE` and `PHE_EN`, rejects newer Zhaoxin-family CPUs due to self-test failures, then chooses either classic or Nano algorithm definitions by CPU model.
- Non-Nano multipart updates route block-aligned work through a fallback ahash transform while preserving and restoring the hash core state around each call.
- `finup` uses PadLock assembly instructions directly when the total count fits the instruction interface; otherwise it falls back to the software/ahash path.
- Nano variants use hardware for block-by-block `update`, then the shared `finup` path closes the digest.
- Import/export allow stateful hashing to survive request serialization by copying or masking aligned core state.

## Dependencies
- Uses crypto hash internals, PadLock CPU feature detection, SHA1/SHA256 state definitions, and ahash fallback allocation.
- Requires aligned descriptor storage sized by `PADLOCK_SHA_DESCSIZE`.

## Integration Points
- Registers shash algorithms under `sha1`/`sha256` with PadLock-specific driver names, including `-nano` variants on capable CPUs.
- Exposes aliases `sha1-all`, `sha256-all`, `sha1-padlock`, and `sha256-padlock` for crypto API selection.

## Risks
- The driver mixes direct hardware `finup` with fallback-assisted update logic, so state-size mismatches between shash and ahash implementations are explicitly checked and would otherwise corrupt digests.
- Import sanitizes the final state word to prevent faults from malformed user-supplied state; that indicates hardware sensitivity to imported counters.
- CPU-family gating for Zhaoxin means feature bits alone are not considered sufficient.

## Test/Build Signals
- Module init prints a success or failure banner for SHA1/SHA256 acceleration.
- Correct operation depends on self-tests passing for the chosen shash variants; the code comments explicitly mention failures on newer x86 family values.
- Registration/unregistration symmetry across normal and Nano variants provides straightforward module lifecycle validation.
