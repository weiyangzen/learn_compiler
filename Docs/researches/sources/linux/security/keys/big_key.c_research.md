# Research: sources/linux/security/keys/big_key.c
## Purpose
This file implements the `big_key` key type, which stores small payloads in kernel memory and larger payloads encrypted in shmem so they can be swapped.

## Important APIs/Data Structures
- `struct big_key_payload` overlays key payload words with `data`, `path`, and `length`.
- `key_type_big_key` registers preparse, instantiate, revoke, destroy, describe, read, and update operations.
- `BIG_KEY_FILE_THRESHOLD` decides between in-memory and shmem-backed storage.
- Large payloads are encrypted with a random ChaCha20-Poly1305 key stored in the key payload.

## Control Flow
`big_key_preparse()` validates size, sets quota, and either copies small payloads into memory or encrypts large payloads into an anonymous shmem file while keeping the encryption key in memory and pinning the file path. Reads either copy memory data or reopen the shmem file, read encrypted bytes, decrypt, and copy plaintext to the caller. Revoke truncates large shmem data, destroy releases path/key material, update destroys old positive payloads after quota reservation, and late init registers the key type.

## Dependencies
The file depends on key type infrastructure, user key helpers, shmem, VFS file I/O, random bytes, sensitive memory freeing, and ChaCha20-Poly1305 crypto.

## Integration Points
The key subsystem registers this type under `CONFIG_BIG_KEYS`. Userspace can create/read/update `big_key` keys through keyctl interfaces. Quota and lifecycle callbacks integrate with generic key management.

## Risks
Large payload confidentiality depends on unique random keys and correct nonce assumptions; comments note the zero nonce is safe only because each file has a random key and update creates new storage. Shmem read/write errors must not leak sensitive buffers. Overlaying key payload words requires the build-time size assertion to remain true.

## Test/Build Signals
Signals include key type registration, rejection of zero or >1 MiB payloads, small payload readback, large payload encrypted shmem readback, update/revoke/destroy cleanup, and memory-safety checks around error paths.
