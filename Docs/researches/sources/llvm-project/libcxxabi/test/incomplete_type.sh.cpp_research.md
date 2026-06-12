# Research: sources/llvm-project/libcxxabi/test/incomplete_type.sh.cpp

## Purpose
Checks Itanium ABI matching for pointer and pointer-to-member exceptions involving incomplete and complete class types across translation units.

## Important APIs/Data Structures
Declares `NeverDefined`, `IncompleteAtThrow`, and `CompleteAtThrow` cases, throw helper functions, catch handlers, and explicit lit compile/link/run commands for two object files.

## Control Flow
The same source is compiled twice with and without `TU_ONE`, linked together, and run. One translation unit throws pointer/member-pointer exceptions while the other catches and compares type-info behavior.

## Dependencies
Direct includes/imports: stdio.h, cstring, cassert, typeinfo. Lit annotations: UNSUPPORTED: no-exceptions; UNSUPPORTED: no-rtti; RUN: %{cxx} %{flags} %{compile_flags} -Wno-unreachable-code -c %s -o %t.one.o; RUN: %{cxx} %{flags} %{compile_flags} -Wno-unreachable-code -c %s -o %t.two.o -DTU_ONE; RUN: %{cxx} %{flags} %t.one.o %t.two.o %{link_flags} -o %t.exe; RUN: %{exec} %t.exe. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
The core risk is RTTI equality for incomplete `__pbase_type_info`: comparing only type_info addresses is insufficient when incomplete flags are involved.

## Test/Build Signals
Unsupported for `no-exceptions` and `no-rtti`; lit `RUN:` lines compile two TUs, link, then execute.
