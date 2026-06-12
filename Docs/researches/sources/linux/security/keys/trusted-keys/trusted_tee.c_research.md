# Research: sources/linux/security/keys/trusted-keys/trusted_tee.c

## Purpose
Implements the TEE trusted-key provider using an OP-TEE Trusted Application to generate, seal, and unseal symmetric key material.

## Important APIs and Data Structures
- `trusted_key_tee_private` stores TEE device, context, session ID, and shared-memory pool.
- TA commands are `TA_CMD_GET_RANDOM`, `TA_CMD_SEAL`, and `TA_CMD_UNSEAL`.
- `trusted_key_driver` is a `tee_client_driver` matched by a fixed TA UUID.
- `trusted_key_tee_ops` exposes non-migratable init/seal/unseal/get_random/exit callbacks.

## Control Flow
`trusted_tee_init()` registers the TEE client driver. Probe opens an OP-TEE context with registered memory support, opens a TA session, registers `key_type_trusted`, and stores device/session state. Seal, unseal, and get-random register kernel buffers as shared memory, invoke the TA command with memref parameters, then update key or blob lengths from returned memref sizes. Remove unregisters the key type and closes the session and context.

## Dependencies
Depends on the TEE client framework, OP-TEE capabilities, UUID matching, trusted-key headers, and shared memory registration through `tee_shm_register_kernel_buf()`.

## Integration Points
Selected by `trusted_core.c` as source `tee`. Unlike several hardware wrappers, this backend supplies its own random generator, so `trusted.rng=tee` can use the TA.

## Risks
The global `pvt_data` assumes one active trusted-key TA device. Shared memory spans `p->key` and `p->blob`, so trusted-key payload layout assumptions matter. TA return codes are collapsed to `-EFAULT`, which can obscure provider-specific failures.

## Test/Build Signals
Requires `CONFIG_TEE` and a matching TA UUID. Tests should cover probe failure without OP-TEE registered memory, TA command failures, correct blob/key length propagation, driver removal cleanup, and `trusted.rng=tee` behavior.
