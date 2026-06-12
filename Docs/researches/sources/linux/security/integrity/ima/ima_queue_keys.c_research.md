# Research: sources/linux/security/integrity/ima/ima_queue_keys.c
## Purpose
This file defers measurement of asymmetric keys until custom IMA policy is available, preventing early key additions from being lost when key measurement rules are loaded later.

## Important APIs/Data Structures
- `struct ima_key_entry` instances, defined in IMA headers, hold duplicated key payload, payload length, and keyring name.
- `ima_queue_key()` attempts to enqueue key material before key processing is enabled.
- `ima_process_queued_keys()` flips the processing state and drains or frees queued keys.
- `ima_init_key_queue()` schedules a delayed worker that expires the queue after five minutes.
- `ima_should_queue_key()` reports whether new keys should still be queued.

## Control Flow
Early key events call `ima_queue_key()`, which duplicates payload and keyring name and appends to `ima_keys` only while `ima_process_keys` is false. Loading a custom policy calls `ima_process_queued_keys()`, which sets `ima_process_keys`, cancels the timeout if still pending, and measures each queued payload with `process_buffer_measurement()`. If the timeout worker fires first, it sets `timer_expired`; queued entries are freed without measurement.

## Dependencies
The file depends on Linux workqueues, key descriptions from `struct key`, IMA buffer measurement APIs, the global nop mount idmap, and integrity audit helpers for allocation failures. It is meaningful with asymmetric key measurement support.

## Integration Points
IMA asymmetric-key hooks use this queue before the policy can select `KEY_CHECK` and keyring filters. `ima_policy.c` calls `ima_process_queued_keys()` after custom policy activation. Measurement integration passes the keyring name as both event name and `func_data` for policy matching.

## Risks
The timeout is a policy tradeoff: keys are dropped if a custom policy is not loaded before expiration. Payloads are duplicated in kernel memory, so high early key volume can create memory pressure. `ima_process_keys` is checked locklessly by `ima_should_queue_key()`, so callers must tolerate race-driven immediate processing decisions.

## Test/Build Signals
Tests should cover queue-before-policy, drain-after-policy, timeout-freeing, ENOMEM audit behavior, and no double-processing when multiple callers race into `ima_process_queued_keys()`.
