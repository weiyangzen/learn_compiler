# Research: sources/linux/include/linux/uidgid.h

## Purpose
This header provides the typed kernel UID/GID API. It separates internal kernel IDs (`kuid_t`, `kgid_t`) from userspace `uid_t`/`gid_t`, which matters when user namespaces remap IDs.

## Important APIs/Data Structures
Key APIs are `KUIDT_INIT`, `KGIDT_INIT`, `GLOBAL_ROOT_UID`, `GLOBAL_ROOT_GID`, `INVALID_UID`, `INVALID_GID`, comparison helpers, validity checks, namespace conversion helpers (`make_kuid`, `from_kuid`, `from_kuid_munged`, and GID equivalents), and map helpers (`map_id_down`, `map_id_up`, `map_id_range_up`).

## Control Flow
Most control flow is compile-time. With `CONFIG_MULTIUSER`, raw typed values are exposed through `__kuid_val` and `__kgid_val`; otherwise all values collapse to zero. With `CONFIG_USER_NS`, conversions are external; otherwise inline conversions are identity mappings with overflow fallback for munged output.

## Dependencies
It depends on `uidgid_types.h`, `highuid.h`, `struct user_namespace`, `init_user_ns`, and `struct uid_gid_map`.

## Integration Points
Credentials, filesystems, IPC, and namespace code include this header to compare and translate IDs safely across namespace boundaries.

## Risks
Using `__kuid_val` directly bypasses namespace translation. Invalid IDs use all-bits-one casts, so signedness and overflowuid/overflowgid behavior must be preserved.

## Test/Build Signals
Build coverage comes from `CONFIG_MULTIUSER` and `CONFIG_USER_NS` combinations. Runtime signals are namespace mapping tests and filesystem permission tests that validate overflow and unmapped ID handling.
