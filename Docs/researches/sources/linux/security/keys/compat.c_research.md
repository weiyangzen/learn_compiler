# Research: sources/linux/security/keys/compat.c
## Purpose
This file implements the 32-bit compatibility wrapper for the `keyctl` syscall on 64-bit architectures.

## Important APIs/Data Structures
- `COMPAT_SYSCALL_DEFINE5(keyctl, ...)` dispatches compat arguments to native keyctl helper functions.
- Uses `compat_ptr()` to translate 32-bit user pointers for pointer-bearing commands.
- Dispatch includes keyring operations, key updates, instantiation, DH compute, asymmetric pkey operations, move, capabilities, and watch operations.

## Control Flow
The syscall switches on the keyctl option, adapts arguments as needed, and calls the corresponding native helper. Unsupported options return `-EOPNOTSUPP`. PKEY query validates an unused compat argument before dispatch.

## Dependencies
The file depends on syscall, keyctl, compat, slab, and internal key subsystem declarations.

## Integration Points
Built under `CONFIG_COMPAT`, this preserves keyctl ABI behavior for 32-bit userspace on 64-bit kernels. It calls `compat_keyctl_dh_compute()` when DH operations are configured.

## Risks
Pointer conversion mistakes can corrupt userspace ABI or create security bugs. The switch must stay synchronized with native keyctl command support. Commands with structure arguments may need dedicated compat translation.

## Test/Build Signals
Signals include compat builds, 32-bit keyctl smoke tests for pointer and non-pointer commands, DH compat tests, pkey compat tests, and expected `-EOPNOTSUPP` for unknown options.
