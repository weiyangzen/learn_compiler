# Research: sources/llvm-project/compiler-rt/lib/tsan/go/test.c

## Purpose
Smoke test for the Go TSan runtime C ABI.

## Important APIs/Data Structures
Declares Go-facing `__tsan_*` functions, `symbolize_cb`, global `current_proc`, `go_heap`, `buf0`, and dummy PCs `foobar`/`barfoo`.

## Control Flow
The test initializes TSan, maps a Go-like heap region, maps shadow, records malloc/free, creates goroutines and processors, performs read/write/acquire/release operations, ends goroutines, destroys a proc, and finalizes.

## Dependencies
Depends on mmap, errno/stdio/stdlib, and the Go TSan runtime object built by `buildgo.sh`.

## Integration Points
Validates that `tsan_go.cpp` exposes the ABI and can run basic goroutine, memory, and synchronization events outside the full Go runtime.

## Risks
Fixed heap addresses are architecture-sensitive; riscv64 sv39 has a special adjustment. `__tsan_fini` exits, so the test depends on configured race exit behavior.

## Test/Build Signals
Test signal is the linked `test` binary exiting successfully under `GORACE=exitcode=0 atexit_sleep_ms=0`.
