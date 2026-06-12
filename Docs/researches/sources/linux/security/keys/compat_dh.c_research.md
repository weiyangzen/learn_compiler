# Research: sources/linux/security/keys/compat_dh.c
## Purpose
This file adapts 32-bit compat keyctl Diffie-Hellman KDF parameters to the native DH compute implementation.

## Important APIs/Data Structures
- `compat_keyctl_dh_compute()` is the compat entry point for `KEYCTL_DH_COMPUTE`.
- `struct compat_keyctl_kdf_params` is copied from userspace and converted into native `struct keyctl_kdf_params`.

## Control Flow
If no KDF parameters are supplied, the function delegates directly to `__keyctl_dh_compute()`. Otherwise it copies the compat structure, converts `hashname` and `otherinfo` pointers with `compat_ptr()`, copies `otherinfolen` and spare bytes, then calls the native implementation.

## Dependencies
The file depends on user-copy helpers and internal key subsystem declarations for native DH compute.

## Integration Points
`compat.c` dispatches compat `KEYCTL_DH_COMPUTE` here. `dh.c` implements the shared native computation.

## Risks
The compat wrapper must preserve validation by passing spare bytes through to native code. Incorrect pointer conversion would break 32-bit userspace or read wrong memory.

## Test/Build Signals
Signals include compat builds with `CONFIG_KEY_DH_OPERATIONS`, 32-bit DH compute without KDF, with KDF, invalid user pointers returning `-EFAULT`, and native validation rejecting nonzero spare fields.
