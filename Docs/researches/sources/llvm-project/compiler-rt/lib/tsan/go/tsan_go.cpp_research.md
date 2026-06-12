# Research: sources/llvm-project/compiler-rt/lib/tsan/go/tsan_go.cpp

## Purpose
Implements the ThreadSanitizer runtime interface used by the Go runtime.

## Important APIs/Data Structures
Important APIs include initialization/finalization, shadow mapping, read/write/range hooks, function enter/exit, malloc/free, goroutine/proc lifecycle, acquire/release variants, mutex hooks, ignore-sync hooks, and report count. Symbolization callbacks use `SymbolizeCodeContext` and `SymbolizeDataContext`.

## Control Flow
Go calls `__tsan_init` with a callback, receives a main thread and processor, then reports memory/synchronization/goroutine events through C ABI functions. Symbolization and current processor lookup call back into Go. Finalization reports and exits with TSan status.

## Dependencies
Depends on TSan RTL, symbolization/report types, sanitizer common allocation/string helpers, and the callback contract supplied by Go.

## Integration Points
This is the bridge between Go race detector instrumentation/runtime and the shared TSan engine compiled by `buildgo.sh`.

## Risks
The callback protocol is implicit and command-number based. `__tsan_fini` exits the process. Some interceptor/dynamic annotation hooks are intentionally empty for Go.

## Test/Build Signals
Build signal is inclusion in `race_${GOOS}_${GOARCH}.syso`. Runtime signal is `go/test.c` passing and report count/query behavior from Go.
