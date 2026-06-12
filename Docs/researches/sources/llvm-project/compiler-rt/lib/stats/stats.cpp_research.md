# Research: sources/llvm-project/compiler-rt/lib/stats/stats.cpp

## Purpose
Implements the process-wide sanitizer statistics registry and report writer.

## Important APIs/Data Structures
Key state includes `modules`, `modules_mutex`, `stats_fd`; APIs are `__sanitizer_stats_register`, `__sanitizer_stats_unregister`, and internal `WriteFullReport`/`WriteModuleReport`.

## Control Flow
Modules register a pointer to their `StatModule` list. On unregister, exit, or SIGUSR2, the runtime opens `SANITIZER_STATS_PATH`, writes pointer-size metadata, module path names, and little-endian address-offset/count pairs terminated by zero pairs.

## Dependencies
Depends on sanitizer common file, env, vector, symbolizer, and POSIX signal support when available.

## Integration Points
Receives module lists from `stats_client.cpp` and resolves module bases through the sanitizer symbolizer for report consumers.

## Risks
Signal-handler work calls complex runtime code and is limited to POSIX guarded use. If the env var is absent or file open fails, reports are skipped. Module lookup must succeed for meaningful offsets.

## Test/Build Signals
Build signal is `clang_rt.stats`. Runtime signals are output file creation through `SANITIZER_STATS_PATH` and report flushing at module unload, SIGUSR2, and process exit.
