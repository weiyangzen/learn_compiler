# Research: sources/linux/tools/include/uapi/linux/fscrypt.h

## Purpose

`fscrypt.h` defines the userspace API for filesystem encryption policy and key management. It covers legacy v1 policies, recommended v2 policies, key specifiers, key add/remove/status payloads, and encryption-related ioctls.

## Important APIs and Data Structures

Important structures are `fscrypt_policy_v1`, `fscrypt_key`, `fscrypt_policy_v2`, `fscrypt_get_policy_ex_arg`, `fscrypt_key_specifier`, `fscrypt_provisioning_key_payload`, `fscrypt_add_key_arg`, `fscrypt_remove_key_arg`, and `fscrypt_get_key_status_arg`. Constants include policy flags, encryption mode IDs, key descriptor/identifier sizes, key specifier types, key status values, key removal flags, and `FS_IOC_*ENCRYPTION*` ioctl definitions.

## Control Flow

Userspace sets or queries encryption policy, adds keys by raw material or provisioning key reference, removes keys, and checks key status. Versioned policy structs and `policy_size` allow callers to negotiate v1 versus v2 policy formats.

## Dependencies

The header includes `<linux/ioctl.h>` and `<linux/types.h>`. It is also included from `fs.h` for non-kernel users.

## Integration Points

It integrates encrypted filesystem directories, keyring/provisioning workflows, and generic filesystem ioctls under the `FS_IOC_*` namespace.

## Risks

Legacy v1 policy has weak verification semantics and is explicitly not recommended for new directories. Flexible array payloads require exact sizing, reserved fields must be zero, and key identifiers/descriptors must match the policy version.

## Test and Build Signals

Signals include ioctl ABI size checks, policy set/get round trips for v1 and v2, add/remove/status tests for descriptor and identifier keys, and encrypted file access behavior before and after key removal.
