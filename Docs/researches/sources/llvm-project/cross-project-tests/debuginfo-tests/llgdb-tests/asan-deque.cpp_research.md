# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llgdb-tests/asan-deque.cpp

## Purpose
LLDB/GDB debug-info regression test used by the LLVM cross-project debuginfo suite. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: A, __attribute__, main.
- C/C++ types detected: A.
- test directives: RUN: %clangxx -arch x86_64 %target_itanium_abi_host_triple -O1 -g %s -o %t.out -fsanitize=address; RUN: %test_debuginfo %s %t.out; REQUIRES: !asan, compiler-rt, system-darwin; UNSUPPORTED: apple-lldb-pre-1000; XFAIL: !system-darwin && gdb-clang-incompatibility; plus 3 more.
- included headers: deque.
- configuration keys touched: sink.

## Control Flow
- Runtime control starts in the detected function bodies, usually main or a small helper called by main, to create a predictable debug trace.
- lit consumes RUN/REQUIRES/XFAIL-style directives before invoking the compiler, debugger, or FileCheck pipeline.

## Dependencies
- includes deque
- depends on lit substitution variables and debugger/compiler tools referenced by RUN lines

## Integration Points
- Integrated through llgdb test scripts that compile the fixture and drive LLDB/GDB commands.

## Risks
- Debugger command syntax and pretty-printed output may differ across LLDB/GDB revisions.

## Test/Build Signals
- Embedded test signals: RUN: %clangxx -arch x86_64 %target_itanium_abi_host_triple -O1 -g %s -o %t.out -fsanitize=address; RUN: %test_debuginfo %s %t.out; REQUIRES: !asan, compiler-rt, system-darwin; UNSUPPORTED: apple-lldb-pre-1000; XFAIL: !system-darwin && gdb-clang-incompatibility; CHECK: 1234; plus 2 more directives.
