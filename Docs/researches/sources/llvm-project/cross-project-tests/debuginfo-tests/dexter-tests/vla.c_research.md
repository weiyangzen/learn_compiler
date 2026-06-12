# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter-tests/vla.c

## Purpose
This is a focused Dexter regression test for debug information around C variable-length arrays. It compiles a small GNU11 C program with LLDB-oriented debug info and asks Dexter to confirm that elements of a VLA can be evaluated at a labeled source line.

## Important APIs/Data Structures
The source defines `init_vla(int size)` and `main`. The key data structure is the stack-allocated `int vla[size]`, whose length depends on the runtime `size` argument. Dexter annotations use `DexLabel('end_init')` to name the assignment line and `DexExpectWatchValue` to expect `vla[0] == 23` and `vla[1] == 22`.

## Control Flow
`main` calls `init_vla(23)`. `init_vla` initializes each VLA element to `size - i`, then writes `vla[0] = size` at the labeled line. Dexter resolves `ref('end_init')` during command parsing and evaluates both watches when execution reaches that line.

## Dependencies
The RUN lines depend on `%clang`, `%dexter`, LLDB support, and LLVM lit substitutions. The test requires `lldb` and is unsupported on Windows.

## Integration Points
This file integrates with Dexter command parsing through source comments and with debugger watch collection through `DexExpectWatchValue`. It exercises the LLDB debugger path after Clang emits debug info for a runtime-sized array.

## Risks
The test is sensitive to debugger expression support for VLA indexing, debug-info format differences, and optimization settings. It uses `-O0` to avoid optimized-away locals, but platform-specific LLDB behavior can still affect watch evaluation.

## Test/Build Signals
Expected signal is a Dexter score that does not fail below `1.0`. Build signal is successful Clang compilation with `-std=gnu11 -O0 -glldb`; runtime signal is both watch values being observed at `end_init`.
