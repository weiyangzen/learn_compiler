# Research: sources/linux/fs/pnode.h

## Purpose
`pnode.h` declares the internal mount propagation interface and provides macros for interpreting and mutating propagation-related mount flags. It is the local contract between propagation logic in `pnode.c` and broader mount namespace code.

## Important APIs/Data Structures
The header centers on `struct mount` from `mount.h`. It defines tests and mutators such as `IS_MNT_SHARED()`, `IS_MNT_SLAVE()`, `IS_MNT_NEW()`, `CLEAR_MNT_SHARED()`, `IS_MNT_UNBINDABLE()`, `IS_MNT_MARKED()`, `SET_MNT_MARK()`, `CLEAR_MNT_MARK()`, and `IS_MNT_LOCKED()`. It also defines clone/copy flags: `CL_EXPIRE`, `CL_SLAVE`, `CL_COPY_UNBINDABLE`, `CL_MAKE_SHARED`, `CL_PRIVATE`, and `CL_COPY_MNT_NS_FILE`. `set_mnt_shared()` and `peers()` are the inline helper APIs.

## Control Flow
This file does not implement multi-step control flow, but its macros drive branch decisions throughout mount propagation. `set_mnt_shared()` clears the sharing mask and sets `T_SHARED`, while `peers()` treats two mounts as peers only when they have the same nonzero group id. The function declarations describe the propagation lifecycle: change flags, copy trees, propagate mount attachments, evaluate overmount risk, handle busy/unlock checks, and propagate unmounts.

## Dependencies
It includes `<linux/list.h>` and `"mount.h"`, so it depends on internal mount definitions and flag constants such as `T_SHARED`, `T_SHARED_MASK`, `T_UNBINDABLE`, `T_MARKED`, and `MNT_LOCKED`. It also mentions `struct path`, `struct mountpoint`, and `struct mnt_namespace` through function prototypes.

## Integration Points
The header is consumed by `pnode.c` and mount-management files that need to call propagation routines. It exposes helper contracts for `copy_tree()`, `is_path_reachable()`, `count_mounts()`, `mnt_set_mountpoint()`, and `mnt_change_mountpoint()`, making it a hub for internal mount namespace operations.

## Risks
Because these are low-level macros, misuse can silently corrupt propagation state. `IS_MNT_SLAVE()` is based on `mnt_master`, not a flag bit, so callers must maintain master pointers correctly. Temporary mark flags must not escape propagation operations. `peers()` requires a nonzero group id, so code that clears group ids too early changes propagation behavior.

## Test/Build Signals
Build signals are compile-time validation of internal mount prototypes and flag names. Runtime signals are indirect: mount namespace tests for shared/slave/private/unbindable transitions, recursive bind behavior, and propagation-aware unmounting validate this header's contract.
