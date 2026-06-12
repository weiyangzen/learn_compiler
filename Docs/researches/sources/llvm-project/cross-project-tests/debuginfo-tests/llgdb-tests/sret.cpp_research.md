# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llgdb-tests/sret.cpp

## Purpose
LLDB/GDB debug-info regression test used by the LLVM cross-project debuginfo suite. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: m_int, B, main.
- C/C++ types detected: A, B.
- test directives: REQUIRES: system-darwin || has-gdb; XFAIL: system-darwin; UNSUPPORTED: system-linux; RUN: %clangxx %target_itanium_abi_host_triple -O0 -g %s -c -o %t.o; RUN: %clangxx %target_itanium_abi_host_triple %t.o -o %t.out; plus 4 more.
- configuration keys touched: operator, m_int.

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
- Embedded test signals: REQUIRES: system-darwin || has-gdb; XFAIL: system-darwin; UNSUPPORTED: system-linux; RUN: %clangxx %target_itanium_abi_host_triple -O0 -g %s -c -o %t.o; RUN: %clangxx %target_itanium_abi_host_triple %t.o -o %t.out; RUN: %test_debuginfo %s %t.out; plus 3 more directives.
