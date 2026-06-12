# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_fuchsia.cpp

## Purpose
Implements standalone LSan runtime hooks for Fuchsia thread lifecycle and startup. It maps Zircon sanitizer thread hooks onto LSan's thread registry and records stack and allocator-cache ranges needed by leak scanning.

## Important APIs/Data Structures
Important APIs include `EarlySanitizerInit`, `LsanOnDeadlySignal`, `ThreadContext::OnCreated`, `ThreadContext::OnStarted`, `ThreadStart`, `InitializeMainThread`, `GetAllThreadAllocatorCachesLocked`, `InstallAtExitCheckLeaks`, `InstallAtForkHandler`, `UseExitcodeOnLeak`, and the four `__sanitizer_*thread*hook` functions.

## Control Flow
Before thread creation, Fuchsia passes stack bounds into `ThreadCreate`; a failed creation finishes the registry entry. In the new thread, `ThreadStart` records allocator cache bounds and starts the registry entry. Main-thread initialization queries current stack bounds and follows the same path. Thread exit finishes the current LSan thread.

## Dependencies
Depends on `<zircon/sanitizer.h>`, `lsan.h`, `lsan_allocator.h`, and the Fuchsia `ThreadContext` declaration in `lsan_fuchsia.h`. The file is compiled only under `SANITIZER_FUCHSIA`.

## Integration Points
Integrates with `lsan_common_fuchsia.cpp` through allocator-cache collection, with sanitizer runtime startup through `EarlySanitizerInit`, and with common thread registry operations through `ThreadCreate`, `ThreadStart`, `ThreadFinish`, and `EnsureMainThreadIDIsCorrect`.

## Risks
Risks include mismatched hook ordering, incorrect stack bounds from the system hook, leaked registry entries after failed thread creation, and allocator cache range assumptions changing. Deadly-signal handling is currently empty for Fuchsia standalone LSan.

## Test/Build Signals
Build signals are the Fuchsia sanitizer hook symbols from the system runtime. Tests should create successful and failed threads, detached threads, main-thread initialization, allocator-cache scanning, and exit-code behavior from `UseExitcodeOnLeak`.

