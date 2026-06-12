# Research: sources/gcc/libsanitizer/lsan/lsan_common_fuchsia.cpp

## Purpose
This file provides the Fuchsia-specific implementation of the common leak-check hooks. Its main job is to replace generic stop-the-world/root discovery with Zircon’s process memory snapshot API and to integrate leak status into Fuchsia’s process-exit hook.

## Important APIs/data structures
- TLS `disable_counter` implements per-thread leak-check suppression.
- `ExitHook(int status)` decides whether to run leak checking on process exit and whether to substitute `common_flags()->exitcode`.
- `LockStuffAndStopTheWorld(...)` builds a local `Params` struct with allocator-cache addresses, the generic callback, and the active `CheckForLeaksParam`.
- The file exports `__sanitizer_process_exit_hook` for `_Exit` interception.

## Control flow
`ExitHook` checks `detect_leaks` and `leak_check_at_exit`, then chooses `DoLeakCheck()` or `DoRecoverableLeakCheckVoid()` depending on `UseExitcodeOnLeak()`. `LockStuffAndStopTheWorld` installs four snapshot callbacks for globals, stacks, registers, and TLS; the final callback additionally scans extra fake-stack ranges before delegating back into the generic leak checker.

## Dependencies
It depends on `zircon/sanitizer.h`, `sanitizer_stoptheworld_fuchsia.h`, thread-registry helpers, `lsan_allocator.h`, `lsan_thread.h`, and `sanitizer_flags.h`. Unlike Linux, it does not need a dynamic-linker discovery path.

## Integration points
This file plugs into the generic engine through the platform hooks declared in `lsan_common.h`. It is coupled to `lsan_fuchsia.cpp`, which provides the thread model and the `UseExitcodeOnLeak()` definition referenced here.

## Risks
Correctness depends on Zircon’s snapshot callbacks covering every live root set in the expected order. TLS scanning has special-case logic to exclude allocator caches, so an incorrect cache list or range split can create false positives or hide reachable chunks. Because `HandleLeaks()` is intentionally empty here, exit-code handling depends on the Fuchsia hook path staying intact.

## Test/build signals
The implementation is compiled only under `CAN_SANITIZE_LEAKS && SANITIZER_FUCHSIA`, and it forces linkage of the Zircon ABI with `#pragma comment(lib, "zircon")`. The file itself documents that Fuchsia can safely change `_Exit` status without calling `Die()`, which is a platform-specific behavioral difference worth testing.
