# Research: sources/linux/security/landlock/tsync.h

## Purpose
This header exposes the Landlock thread-synchronization entry point used when a ruleset restriction must be propagated to sibling threads.

## Important APIs/Data Structures
- `landlock_restrict_sibling_threads(const struct cred *old_cred, const struct cred *new_cred)` is the single exported function.
- It includes `<linux/cred.h>` because the function signature uses `struct cred`.

## Control Flow
The header contains no executable control flow. It creates the compile-time contract between the Landlock syscall implementation and `tsync.c`.

## Dependencies
The declaration depends on kernel credential types. Implementation details such as task work, completions, and RCU remain private to `tsync.c`.

## Integration Points
`syscalls.c` includes this header and invokes the function when `LANDLOCK_RESTRICT_SELF_TSYNC` is present. This keeps cross-thread enforcement isolated from the syscall validation logic.

## Risks
The main risk is semantic rather than syntactic: callers must pass the current credentials and the prepared replacement credentials in the expected order. A signature mismatch would be caught at build time.

## Test/Build Signals
Compilation validates the header against `tsync.c` and `syscalls.c`. Runtime tests for `LANDLOCK_RESTRICT_SELF_TSYNC` indirectly verify this interface.
