# Research: sources/llvm-project/lldb/source/Host/macosx/objcxx/PosixSpawnResponsible.h

## Purpose
Provides a helper to set Darwin's posix-spawn responsibility-disclaim flag when launching debuggees, so TCC responsibility can belong to the child rather than LLDB.

## Important APIs/Data Structures
- Declares `responsibility_spawnattrs_setdisclaim(posix_spawnattr_t *, bool)`.
- `setup_posix_spawn_responsible_flag(posix_spawnattr_t *attr)` dynamically resolves that symbol once and calls it when available.
- Uses `dispatch_once_t` for thread-safe lazy lookup.

## Control Flow
On first call, `dispatch_once` resolves `responsibility_spawnattrs_setdisclaim` from `RTLD_DEFAULT` with `dlsym`. If present, the helper calls it with `true`; otherwise it returns success (`0`) so older systems continue without the feature.

## Dependencies
Depends on `<spawn.h>`, dispatch, and dynamic loader APIs.

## Integration Points
Called by macOS `Host.mm` during `posix_spawn` setup for debug launches in graphical sessions unless TCC inheritance is requested.

## Risks
The target symbol is private/availability-sensitive. Returning success when absent is intentional compatibility behavior but means callers cannot tell whether responsibility was actually set.

## Test/Build Signals
Build on macOS SDKs with and without the symbol should succeed. Launch tests can verify the helper does not fail on older systems and returns propagated errors when the function exists but fails.
