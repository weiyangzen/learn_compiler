# Research: sources/linux/tools/perf/util/include/asm/uaccess.h

## Purpose
This compatibility header supplies minimal user-access macros for perf's user-space build. It mimics kernel `uaccess` names enough for shared code paths that read directly from process-local memory.

## Important APIs/Data Structures
`__get_user(src, dest)` assigns `*dest` into `src` and returns `0`. `get_user` aliases `__get_user`. `access_ok(addr, size)` always returns `1`.

## Control Flow
The macro expansion for `__get_user` performs a direct dereference and then reports success. `access_ok` has no validation path and unconditionally permits the access.

## Dependencies
The file has no includes. It depends on callers using pointers that are valid in the perf process context rather than true kernel/user boundary pointers.

## Integration Points
This is used by perf code that imports kernel-style helpers expecting `get_user()` and `access_ok()`. It keeps such code buildable in user space without kernel exception handling.

## Risks
Unlike kernel `uaccess`, this implementation cannot catch faults or validate address ranges. Passing an invalid pointer can crash the tool, and callers must not infer any security boundary from `access_ok()`.

## Test/Build Signals
Compile coverage confirms macro availability. Runtime tests should exercise only known-good process-local addresses; invalid-address behavior is intentionally not protected here.
