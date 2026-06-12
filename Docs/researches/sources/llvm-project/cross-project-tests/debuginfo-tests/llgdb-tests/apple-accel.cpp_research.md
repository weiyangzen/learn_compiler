# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llgdb-tests/apple-accel.cpp

## Purpose
LLDB/GDB debug-info regression test used by the LLVM cross-project debuginfo suite. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: main.
- test directives: REQUIRES: system-darwin; RUN: %clang %s %target_itanium_abi_host_triple -gdwarf-2 -O0 -c -g -o %t-ex; RUN: llvm-objdump --section-headers %t-ex | FileCheck %s; RUN: %clang %s %target_itanium_abi_host_triple -gdwarf-4 -O0 -c -g -o %t-ex; RUN: llvm-objdump --section-headers %t-ex | FileCheck %s.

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
- Embedded test signals: REQUIRES: system-darwin; RUN: %clang %s %target_itanium_abi_host_triple -gdwarf-2 -O0 -c -g -o %t-ex; RUN: llvm-objdump --section-headers %t-ex | FileCheck %s; RUN: %clang %s %target_itanium_abi_host_triple -gdwarf-4 -O0 -c -g -o %t-ex; RUN: llvm-objdump --section-headers %t-ex | FileCheck %s.
