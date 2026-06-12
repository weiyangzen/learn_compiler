# Research: sources/linux/security/integrity/ima/ima_asymmetric_keys.c

## Purpose
This file implements the IMA LSM hook for measuring asymmetric key payloads when keys are created or updated.

## Important APIs/data structures
- `ima_post_key_create_or_update()` receives keyring, key, payload, flags, and create/update information from the key LSM hook.

## Control flow
The hook ignores non-asymmetric keys and empty payloads. If early boot key queueing is active, it attempts to queue the key payload. Otherwise it calls `process_buffer_measurement()` with `KEY_CHECK`, using the destination keyring description both as the event name and policy `func_data`.

## Dependencies
The file depends on asymmetric key type definitions, IMA buffer measurement APIs, key queue optional stubs, and user namespace headers.

## Integration points
`ima_main.c` registers this hook when `CONFIG_IMA_MEASURE_ASYMMETRIC_KEYS` is enabled. Policy rules can select key measurements by keyring name.

## Risks
The keyring description is used as policy data and measurement event name; missing or unexpected names can prevent policy matches. Early boot queueing changes timing and requires later queue draining.

## Test/build signals
Runtime tests should add/update asymmetric keys in measured keyrings and verify `KEY_CHECK` entries appear. With early boot queueing enabled, tests should verify queued keys are eventually measured.
