# Research: sources/linux/kernel/liveupdate/luo_internal.h

## Purpose
`luo_internal.h` is the private shared header for the Live Update Orchestrator implementation. It defines common ioctl command handling, session/file structures, failure policy, registration locking, and cross-file function prototypes.

## Important APIs and Data Structures
`struct luo_ucmd` wraps a user buffer, user-provided size, and kernel command buffer. `luo_ucmd_respond()` copies versioned ioctl responses back to userspace. `struct luo_file_set` owns a per-session list and serialized file memory. `struct luo_session` stores session name, serialized pointer, list state, retrieved flag, file set, and mutex. `luo_restore_fail()` maps restore failures to panic.

## Control Flow
The inline response helper copies the minimum of user and kernel sizes, supporting extensible ioctl structs. The header itself has no lifecycle flow but declares setup, serialize, deserialize, preserve, retrieve, freeze, finish, FLB, and test hooks used across LUO files.

## Dependencies
It includes public liveupdate APIs and user access helpers. It depends on KHO and LUO ABI types indirectly through the C files that implement the declared functions.

## Integration Points
`luo_core.c`, `luo_session.c`, `luo_file.c`, and `luo_flb.c` all include this header. External subsystems interact through public liveupdate APIs, while this header keeps internal session and file-set details shared only inside the directory.

## Risks
`luo_restore_fail()` intentionally panics on restore corruption, so callers must use it only for unrecoverable incoming-state failures. The ioctl response helper assumes `ucmd->ubuffer` and `ucmd->cmd` were validated and populated by the caller.

## Test/Build Signals
Compile-time linkage across LUO objects validates prototypes. ABI tests should exercise undersized and extended ioctl structs, failed `copy_to_user()`, and deserialization failure paths that are expected to panic rather than continue.
