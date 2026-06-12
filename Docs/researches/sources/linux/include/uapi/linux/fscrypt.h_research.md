# Research: sources/linux/include/uapi/linux/fscrypt.h

## Purpose
This header defines the fscrypt userspace ABI for encryption policies, key specification, key add/remove/status ioctls, nonce retrieval, and compatibility names for older userspace.

## Important APIs/Data Structures
Important constants include policy flags, encryption mode IDs, policy versions, descriptor/identifier sizes, key status values, and add/removal flags. Key structs are `fscrypt_policy_v1`, `fscrypt_key`, `fscrypt_policy_v2`, `fscrypt_get_policy_ex_arg`, `fscrypt_key_specifier`, `fscrypt_provisioning_key_payload`, `fscrypt_add_key_arg`, `fscrypt_remove_key_arg`, and `fscrypt_get_key_status_arg`. Ioctls include `FS_IOC_SET_ENCRYPTION_POLICY`, `GET_ENCRYPTION_POLICY_EX`, `ADD_ENCRYPTION_KEY`, remove-key variants, key status, and nonce retrieval.

## Control Flow
Userspace sets directory policies, provisions keys by descriptor or identifier, queries status, and removes keys. The filesystem and fscrypt core validate policy version, mode, flags, and key identifiers before enabling encrypted operations.

## Dependencies
It includes `linux/ioctl.h` and `linux/types.h`.

## Integration Points
It integrates with ext4, f2fs, and other fscrypt-capable filesystems, Linux keyrings for legacy/provisioning flows, hardware-wrapped keys, and file creation/lookup paths.

## Risks
Policy v1 is deprecated and has weaker key verification; new code should prefer v2. Flexible key payloads require exact sizing. Encryption mode IDs are ABI and must stay aligned with kernel fscrypt internals.

## Test/Build Signals
Signals include fscrypt selftests, filesystem encryption xfstests, key add/remove/status tests, v1/v2 policy compatibility checks, and userspace library compilation.
