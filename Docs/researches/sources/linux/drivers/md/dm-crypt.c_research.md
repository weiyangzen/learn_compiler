# Research: sources/linux/drivers/md/dm-crypt.c

## Purpose

`dm-crypt.c` implements the Device Mapper `crypt` target, a block-layer encryption/decryption mapping over one backing device. It parses dm table arguments, allocates crypto transforms, manages keys and IV generation, handles optional authenticated integrity metadata, maps bios to the backing device, and schedules encryption/decryption and I/O submission across workqueues and a write-ordering thread.

## Important APIs/Data Structures

- `struct crypt_config` is the target context. It stores the backing `dm_dev`, start sector, cipher strings, IV operations, key material, crypto transform arrays, mempools, bioset, workqueues, integrity tag sizing, sector size, flags, and write-ordering rbtree.
- `struct dm_crypt_io` is per-bio state allocated via `ti->per_io_data_size`; it tracks the base bio, integrity metadata buffer, conversion context, pending counts, sector, error, and write-thread rbtree node.
- `struct convert_context` tracks a multi-sector crypto conversion: input/output bios and iterators, current IV sector, tag offset, async request pointer, completion, and AEAD recheck state.
- `struct dm_crypt_request` is appended behind the crypto API request and owns scatterlists plus IV-sector state used by callbacks.
- `struct crypt_iv_operations` abstracts IV modes. This file defines plain, plain64, plain64be, essiv, benbi, null, lmk, tcw, random, eboiv, and elephant implementations.
- Public target hooks are collected in `crypt_target`: `crypt_ctr`, `crypt_dtr`, `crypt_map`, `crypt_status`, suspend/resume hooks, `crypt_message`, `crypt_iterate_devices`, `crypt_io_hints`, and zoned `crypt_report_zones`.

## Control Flow

- Construction starts in `crypt_ctr()`. It parses key size, optional features, cipher syntax, IV mode, IV offset, backing device, start sector, integrity configuration, and zoned-device behavior. It then creates request/page/tag mempools, a bioset, I/O and crypto workqueues, and the `dmcrypt_write` kthread.
- Cipher parsing supports legacy `cipher[:keycount]-mode-iv[:opts]` and `capi:` crypto API syntax. `crypt_ctr_cipher()` allocates transforms, sets the key, and initializes IV private state.
- `crypt_map()` bypasses preflush and discard bios, splits oversized bios when allowed, rejects sector-size-misaligned bios, allocates per-bio integrity metadata when needed, initializes `dm_crypt_io`, and dispatches reads to `kcryptd_io_read()` or writes to crypto conversion.
- Read flow submits a clone to the lower device first. `crypt_endio()` queues decryption after successful read completion; AEAD failures may trigger a re-read into a private buffer for verified error reporting. Decrypted data is copied back for AEAD recheck paths before ending the original bio.
- Write flow allocates a new output bio, encrypts from the original bio into allocated pages, and submits the encrypted clone. Writes may submit inline, via the crypt workqueue, or via the ordered `dmcrypt_write` thread depending on flags, zoned constraints, and async crypto completion.
- `crypt_convert()` walks sector-sized units, allocates crypto API requests, builds scatterlists in `crypt_convert_block_skcipher()` or `crypt_convert_block_aead()`, invokes encrypt/decrypt, and handles synchronous completion, async `-EINPROGRESS`, backlog `-EBUSY`, integrity `-EBADMSG`, and ordinary I/O errors.
- Key lifecycle is controlled by table load and `crypt_message()`. Runtime `key set` and `key wipe` are accepted only while suspended; `crypt_preresume()` rejects resume if no valid key exists.

## Dependencies

- Device Mapper core APIs: target registration via `module_dm`, `dm_get_device`, `dm_submit_bio_remap`, per-bio data, target splitting, status emission, queue limits, and audit helpers from `dm-audit.h`.
- Linux crypto API: `skcipher`, `aead`, `authenc`, AES helpers, MD5, CRC32, hash allocation, async callbacks, and crypto request alignment.
- Block-layer facilities: biosets, bio cloning/allocation, integrity payloads, zoned-device reporting, queue limits, atomic writes, preflush/discard handling, and bio iterators.
- Kernel infrastructure: workqueues, kthreads, mempools, percpu counters, IDA, rbtrees, completions, keyrings, FIPS flag, and memory-allocation context controls.
- Optional key support depends on `CONFIG_KEYS`, `CONFIG_ENCRYPTED_KEYS`, and `CONFIG_TRUSTED_KEYS`; optional integrity support depends on `CONFIG_BLK_DEV_INTEGRITY`.

## Integration Points

- Userspace integrates through dm table lines for the `crypt` target and through target messages for key replacement or wipe.
- The IMA path uses `STATUSTYPE_IMA`; `crypt_status()` emits non-secret cipher and feature metadata for measurement.
- The lower device receives remapped bios at `cc->start + dm_target_offset(...)`; `iterate_devices()` exposes the mapped range to Device Mapper stacking logic.
- Zoned devices force write workqueue restrictions and request zone-append emulation to preserve encryption IV correctness and write ordering.
- Integrity metadata is carried through block integrity payloads and may include AEAD tags and stored IVs.

## Risks

- Key handling is sensitive: table status can expose hex keys unless the key came from a keyring, so callers must understand dm status semantics.
- Async crypto completion is subtle. `ctx->cc_pending`, `io_pending`, inline write waits, and request mempool ownership must stay consistent or bios can complete early, leak requests, or deadlock.
- IV modes have strict compatibility constraints. LMK and TCW require 512-byte sectors, Elephant consumes extra key material, random IV requires integrity IV storage, and AEAD is incompatible with EBOIV.
- Memory pressure paths are high risk because page allocation, mempools, and `bio_alloc_lock` are deliberately structured to avoid reclaim deadlocks.
- AEAD integrity failures are intentionally rechecked before logging. Changes to the recheck flow could either hide corruption or log false positives.
- Zoned-device handling constrains splitting and write submission; bypassing those flags can break ordering or make reads undecryptable after zone append.

## Test/Build Signals

- Build signals include successful registration of `crypt_target`, availability of selected crypto algorithms, and optional compilation against keyring and block-integrity APIs.
- Table-load tests should cover legacy and `capi:` cipher strings, keyring keys, invalid key sizes, IV modes, integrity options, non-default sector sizes, zoned devices, and optional workqueue flags.
- Runtime signals include successful read-after-write through encrypted mappings, correct discard/preflush bypass, dm status/table output, IMA status output, and audit logs from constructor/destructor and AEAD failures.
- Stress signals should include async crypto backlog, memory pressure around page/tag pools, suspend/resume key messages, and large bio splitting boundaries.
