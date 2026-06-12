# Research: sources/libunwind/tests/Gperf-trace.c

## Purpose
Measures the fast-trace path implemented by `unw_backtrace()` rather than repeated explicit `unw_step()` calls.

## Important APIs/Data Structures
`unw_backtrace()`, `unw_getcontext()`, `unw_init_local()`, `unw_set_caching_policy()`, `gettimeofday()`, `setrlimit()`.

## Control Flow
Builds the same recursion shape as `Gperf-simple.c`, but `measure_unwind()` times one `unw_backtrace()` call and normalizes it by discovered depth. It also times cold and warm `unw_getcontext()` and `unw_init_local()` to isolate startup overhead.

## Dependencies
Uses the fast-trace API plus standard timing/resource interfaces.

## Integration Points
Built as `Gperf-trace`, run by the `perf` target, and mirrored by `Lperf-trace.c` for the local-only library.

## Risks
The benchmark depends on cached traceable frame shapes; any unusual frame or cache miss pattern can make results swing sharply or fall back to the slower path.

## Test/Build Signals
The `perf` target prints this benchmark under “Performance of fast unwind”.
