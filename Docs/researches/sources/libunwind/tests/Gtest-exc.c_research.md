# Research: sources/libunwind/tests/Gtest-exc.c

## Purpose
Demonstrates and tests exception-style control transfer by unwinding to an ancestor frame and resuming there.

## Important APIs/Data Structures
`unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_resume()`, `unw_get_reg()`.

## Control Flow
`raise_exception()` captures a cursor, steps upward `depth + 2` frames to skip the helper chain, and calls `unw_resume()` so execution continues in an earlier invocation of `a()`. The top-level assertions check that only the intended frame behaves like the exception handler.

## Dependencies
Uses libunwind and optional IA64 BSP introspection for verbose diagnostics.

## Integration Points
Built as `Gtest-exc` and linked against both generic and local libunwind in `tests/Makefile.am`. `Ltest-exc.c` is the local-only wrapper.

## Risks
This test relies on stable frame counts and non-inlined helper structure. Any compiler change that shortens or rearranges the call chain changes the target depth.

## Test/Build Signals
Direct check target in `Makefile.am`.
