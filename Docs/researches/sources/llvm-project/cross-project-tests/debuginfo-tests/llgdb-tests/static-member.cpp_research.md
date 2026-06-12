# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llgdb-tests/static-member.cpp

## Purpose
LLDB/GDB debug-info regression test used by the LLVM cross-project debuginfo suite. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: main.
- C/C++ types detected: MyClass.
- test directives: REQUIRES: system-darwin || has-gdb; RUN: %clangxx %target_itanium_abi_host_triple -O0 -g %s -o %t -c; RUN: %clangxx %target_itanium_abi_host_triple %t -o %t.out; RUN: %test_debuginfo %s %t.out; XFAIL: !system-darwin && gdb-clang-incompatibility; plus 5 more.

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
- Embedded test signals: REQUIRES: system-darwin || has-gdb; RUN: %clangxx %target_itanium_abi_host_triple -O0 -g %s -o %t -c; RUN: %clangxx %target_itanium_abi_host_triple %t -o %t.out; RUN: %test_debuginfo %s %t.out; XFAIL: !system-darwin && gdb-clang-incompatibility; CHECK: {{struct|class}} MyClass {; plus 4 more directives.
