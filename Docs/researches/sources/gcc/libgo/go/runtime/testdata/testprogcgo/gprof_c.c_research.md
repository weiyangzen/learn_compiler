# Research: sources/gcc/libgo/go/runtime/testdata/testprogcgo/gprof_c.c

## Purpose
This file supplies the C half of a profiling-oriented cgo test. It defines callback functions used by Go profiling logic and a wrapper that re-enters Go, allowing the test to observe cgo context and traceback handling during profiling.

## Important APIs/Data Structures
- Exported Go function declaration: `extern void GoSleep();`
- `struct cgoContextArg { uintptr_t context; }`
- Functions:
  - `gprofCgoContext(void *arg)` writes a non-zero context marker.
  - `gprofCgoTraceback(void *arg)` burns CPU in a volatile loop to keep execution in C long enough for profiling/runtime interactions.
  - `CallGoSleep()` invokes the exported Go sleeper.

## Control Flow
The helpers are intentionally simple:
1. `gprofCgoContext` casts the opaque pointer and stores `1` into its `context` field.
2. `gprofCgoTraceback` performs a long volatile loop, creating a stable C frame region for sampling or traceback collection.
3. `CallGoSleep` re-enters Go through `GoSleep`.

## Dependencies
- `<stdint.h>` and `<stdlib.h>`.
- `_cgo_export`-style exported Go symbol availability for `GoSleep`.
- Build tags in comments show it is excluded for `gccgo`, which matters for integration assumptions.

## Integration Points
- Intended to pair with Go test logic in `gprof.go`, as the comments state.
- `gprofCgoContext` and `gprofCgoTraceback` are callback hooks supplied to Go runtime/profiler facilities.
- `CallGoSleep` exercises Go-from-C transition behavior under profiling load.

## Risks
- The busy loop is timing-sensitive by design; overly aggressive optimization would undermine the test, hence the `volatile` loop variable.
- The context contract is implicit: the caller must pass the correct struct layout.
- Exclusion under `!gccgo` means behavior is runtime-specific rather than universal across Go implementations.

## Test/Build Signals
- The comments explicitly frame the file as companion C definitions for a Go profiling test file that uses `//export`.
- The presence of context and traceback callbacks indicates the test is validating cgo profiling hooks, not generic function calls.
