# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llgdb-tests/asan-blocks.c

## Purpose
LLDB/GDB debug-info regression test used by the LLVM cross-project debuginfo suite. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: f, main, c, b.
- C/C++ types detected: S.
- test directives: RUN: %clang -fblocks %target_itanium_abi_host_triple -arch x86_64 %s -o %t.out -g -fsanitize=address; RUN: %test_debuginfo %s %t.out; REQUIRES: !asan, compiler-rt, system-darwin; XFAIL: !system-darwin && gdb-clang-incompatibility; CHECK: a = ([0] = 0, [1] = 1, [2] = 2, [3] = 3, [4] = 4, [5] = 5, [6] = 6, [7] = 7); plus 2 more.

## Control Flow
- Runtime control starts in the detected function bodies, usually main or a small helper called by main, to create a predictable debug trace.
- lit consumes RUN/REQUIRES/XFAIL-style directives before invoking the compiler, debugger, or FileCheck pipeline.

## Dependencies
- depends on lit substitution variables and debugger/compiler tools referenced by RUN lines

## Integration Points
- Integrated through llgdb test scripts that compile the fixture and drive LLDB/GDB commands.

## Risks
- Debugger command syntax and pretty-printed output may differ across LLDB/GDB revisions.

## Test/Build Signals
- Embedded test signals: RUN: %clang -fblocks %target_itanium_abi_host_triple -arch x86_64 %s -o %t.out -g -fsanitize=address; RUN: %test_debuginfo %s %t.out; REQUIRES: !asan, compiler-rt, system-darwin; XFAIL: !system-darwin && gdb-clang-incompatibility; CHECK: a = ([0] = 0, [1] = 1, [2] = 2, [3] = 3, [4] = 4, [5] = 5, [6] = 6, [7] = 7); CHECK: a = ([0] = 0, [1] = 1, [2] = 2, [3] = 3, [4] = 4, [5] = 5, [6] = 6, [7] = 7); plus 1 more directives.
