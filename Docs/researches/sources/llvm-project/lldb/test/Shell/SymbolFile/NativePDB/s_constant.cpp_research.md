# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/s_constant.cpp

## Purpose
Tests NativePDB interpretation of `S_CONSTANT` records for signed, unsigned, small, large, and enum constants.

## Important APIs/Data Structures
Defines nested namespaces `A::B::C`, several enums with explicit signed/unsigned underlying types, and imports them into `main`. The object is supplied by a companion `Inputs/s_constant.s` assembly file.

## Control Flow
`llvm-mc` assembles the companion CodeView fixture, `%build` links it with clang-cl mode, LLDB sources `Inputs/s_constant.lldbinit`, and FileCheck validates constant lookup and expression output.

## Dependencies
Requires `lld`, `x86`, `llvm-mc`, `%build`, clang-cl link mode, LLDB, FileCheck, and the companion assembly and LLDB command files.

## Integration Points
Exercises NativePDB constant symbol decoding, namespace lookup, enum underlying type handling, and expression/value rendering for constants.

## Risks
Constants with narrow signedness or large 64-bit values can be sign-extended or formatted incorrectly. Namespace lookup must also match the debug-info scope.

## Test/Build Signals
Passing checks confirm LLDB reports the expected constant values and enum types from `S_CONSTANT` records. Local directives include: // REQUIRES: lld, x86; // RUN: llvm-mc -filetype=obj -triple=x86_64-pc-win32 %p/Inputs/s_constant.s > %t.obj; // RUN: %build --compiler=clang-cl --nodefaultlib --mode=link -o %t.exe -- %t.obj; // RUN: %lldb -f %t.exe -s \; // RUN:     %p/Inputs/s_constant.lldbinit | FileCheck %s The file contains 18 CHECK-related assertion line(s).
