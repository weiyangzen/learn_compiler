# Research: sources/linux/drivers/crypto/tegra/tegra-se-key.c

## Purpose
Owns Tegra Security Engine keyslot allocation and programs keys into SE hardware through dedicated host1x command buffers.

## Important APIs/Data Structures
- Global keyslot bitmap `tegra_se_keyslots` guarded by `kslt_lock`: tracks reserved and allocated slots.
- `tegra_keyslot_alloc()` / `tegra_keyslot_free()`: allocate and release dynamic keyslot IDs, returning `0` as the sentinel for failure or invalid slot.
- `tegra_key_prep_ins_cmd()`: writes the command stream that stalls the engine, loads a key manifest, selects a destination slot, writes key words one by one, starts the insert operation, and increments the syncpoint.
- `tegra_key_insert()`: wraps command preparation and `tegra_se_host1x_submit()` under the keyslot mutex.
- Public helpers `tegra_key_submit()`, `tegra_key_submit_reserved()`, `tegra_key_invalidate()`, and `tegra_key_invalidate_reserved()`: insert keys and later overwrite slots with zeros.

## Control Flow
- Dynamic callers use `tegra_key_submit()`: if the provided key ID is not already an allocated valid slot, the function allocates a slot, inserts the key, and leaves the chosen slot ID in the caller-owned variable.
- Reserved-slot callers bypass allocation with `tegra_key_submit_reserved()` and rely on higher layers to choose slot 14 or 15 through inline helpers in `tegra-se.h`.
- Key invalidation paths do not ask hardware for a delete operation; instead they synchronously rewrite the slot with an all-zero AES-sized key and optionally return the slot to the allocator.
- `tegra_key_in_kslt()` lets upper layers detect whether a previously stored key ID still refers to an allocated usable slot.

## Dependencies
- `tegra-se.h` for keyslot limits, manifest callback signature, reserved-slot constants, and host1x opcode helpers.
- `tegra_se_host1x_submit()` from `tegra-se-main.c` for synchronous command execution.
- AES key size constants from `<crypto/aes.h>` and generic kernel mutex/bitops APIs.

## Integration Points
- Called by AES, AEAD, CMAC, and HMAC code to provision persistent or per-request keys before issuing crypto operations.
- Uses the per-device `se->manifest` callback, which is installed by either the AES or hash initialization path, so the same insertion mechanism works for different key purposes.
- Shares the device’s dedicated `keybuf` command buffer allocated during host1x client initialization.

## Risks
- Slot `0` is both reserved and used as the failure sentinel, so callers must continue treating it as “no valid dynamic slot.”
- Key insertion is serialized globally by `kslt_lock`, which keeps correctness simple but can become a bottleneck if many transforms churn keys concurrently.
- Invalidation depends on overwriting keys with zero data rather than explicit hardware erase semantics; if the insert operation fails, key material may remain resident.

## Test/Build Signals
- Build-time signals are straightforward because this file’s interface is small and directly consumed by the other Tegra SE sources.
- Runtime signals include debug logs for allocation failure, correct reuse/freeing of key IDs across transform lifecycle tests, and successful crypto requests after dynamic and reserved-slot key programming.
