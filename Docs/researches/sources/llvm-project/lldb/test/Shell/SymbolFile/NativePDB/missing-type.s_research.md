# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/missing-type.s

## Purpose
Assembly regression test for NativePDB behavior when a symbol references a missing or malformed type record.

## Important APIs/Data Structures
Defines x86_64 Windows assembly for `main` and embeds CodeView debug records that refer to type `S`; the LLDB interface is `lldb-test symbols --find=type --name=S`.

## Control Flow
`llvm-mc` assembles the object, `lld-link` emits the executable and PDB at a fixed base, and `lldb-test` attempts to find type `S`. FileCheck asserts the expected failure or placeholder handling.

## Dependencies
Requires `lld`, `x86`, `llvm-mc`, `lld-link`, `lldb-test`, and FileCheck. The test depends on manually controlled CodeView records in the assembly.

## Integration Points
Targets NativePDB type lookup error handling and conversion of incomplete CodeView type information into LLDB symbol results.

## Risks
Malformed type records can cause crashes, silent omissions, or misleading completed types. Diagnostic and placeholder behavior must remain intentional.

## Test/Build Signals
Passing means the type search for `S` produces the expected checked output instead of aborting symbol parsing. Local directives include: # REQUIRES: lld, x86; # RUN: llvm-mc -triple=x86_64-windows-msvc --filetype=obj %s > %t.obj; # RUN: lld-link /debug:full /nodefaultlib /entry:main %t.obj /out:%t.exe /base:0x140000000; # RUN: lldb-test symbols --find=type --name=S %t.exe | FileCheck %s The file contains 2 CHECK-related assertion line(s).
