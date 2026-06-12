# Research: sources/llvm-project/compiler-rt/lib/stats/stats_client.cpp

## Purpose
Implements the per-module sanitizer statistics client that instrumentation links into executables or DSOs.

## Important APIs/Data Structures
Important pieces are `LookupSymbolFromMain`, global `list`, RAII `RegisterSanStats`, `__sanitizer_stat_init`, and `__sanitizer_stat_report`.

## Control Flow
At load time it looks up process-level register/unregister hooks, registers the module list, and unregisters at unload. Instrumented code initializes modules into the list and atomically increments stat counters while storing caller PCs.

## Dependencies
Depends on Windows `GetProcAddress` or POSIX `dlsym`, sanitizer internal defs, and `stats.h`; it avoids sanitizer_common runtime calls by design.

## Integration Points
Bridges compiler-emitted stat callbacks to the process-wide stats runtime if present, while remaining loadable when the main runtime is absent.

## Risks
If registration hook lookup fails, `module_id` may remain unused but unregister is guarded by hook presence only. Counter overflow traps when the count field wraps.

## Test/Build Signals
Build signal is `clang_rt.stats_client`. Runtime signal is atomic counter increments and successful registration with a linked `clang_rt.stats` runtime.
