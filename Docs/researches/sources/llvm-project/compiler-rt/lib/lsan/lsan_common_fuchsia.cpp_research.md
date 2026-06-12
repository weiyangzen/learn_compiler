# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_common_fuchsia.cpp

## Purpose
Provides Fuchsia-specific support for the common LSan leak checker. It adapts leak checking to Zircon/libc sanitizer hooks that can snapshot globals, stacks, registers, and TLS without using the generic POSIX suspended-thread walker.

## Important APIs/Data Structures
Important APIs include `DisabledInThisThread`, `DisableInThisThread`, `EnableInThisThread`, `ExitHook`, `LockStuffAndStopTheWorld`, `__sanitizer_process_exit_hook`, and callback lambdas for globals, stacks, registers, TLS, and final snapshot processing. The local `Params` structure carries allocator-cache addresses and leak-check arguments.

## Control Flow
The flow locks thread and allocator state, prepares allocator cache exclusions for TLS scanning, calls `__sanitizer_memory_snapshot` with enabled region callbacks, scans each reported region into the common frontier, scans extra stack ranges during the final callback, and then invokes the common leak-check callback with `SuspendedThreadsListFuchsia`. Exit handling runs leak checks before adjusting a zero exit status to the configured leak exit code.

## Dependencies
Depends on `<zircon/sanitizer.h>`, `sanitizer_stoptheworld_fuchsia.h`, sanitizer flags and thread registry support, `lsan_allocator.h`, and `lsan_thread.h`. It links the Zircon system ABI with `#pragma comment(lib, "zircon")`.

## Integration Points
Integrates with the common engine by implementing platform hooks declared in `lsan_common.h`; with Fuchsia libc through `__sanitizer_memory_snapshot` and `__sanitizer_process_exit_hook`; and with thread metadata through `GetAllThreadAllocatorCachesLocked` and `GetThreadExtraStackRangesLocked`.

## Risks
Risks are mostly snapshot-contract risks: allocator cache ranges must be sorted and correctly omitted from TLS, snapshot callbacks must respect flags, and root-region scanning depends on the snapshot rather than process maps. Exit-code handling must avoid unsafe `Die()` behavior noted for Fuchsia.

## Test/Build Signals
Build signals are `CAN_SANITIZE_LEAKS && SANITIZER_FUCHSIA` and Zircon hook availability. Tests should cover leak-check-at-exit status rewriting, TLS allocator cache exclusion, disabled globals/stacks/registers/TLS flags, and root regions reachable only through the snapshot.

