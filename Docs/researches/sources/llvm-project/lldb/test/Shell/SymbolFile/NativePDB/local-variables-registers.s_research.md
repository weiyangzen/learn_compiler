# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/local-variables-registers.s

## Purpose
Assembly-level NativePDB test for optimized local-variable locations represented in registers and register pieces.

## Important APIs/Data Structures
Defines Windows x86_64 assembly for `CreateS(int,char)` and `main`, plus CodeView debug sections for parameters `p1`, `p2`, `argc`, `argv`, local `local`, and struct `S s`. CHECK lines inspect DWARF-expression-like location descriptions synthesized by LLDB.

## Control Flow
`llvm-mc` assembles the file, `lld-link` creates a PDB-backed executable at a fixed image base, then LLDB runs lookup commands from `Inputs/local-variables-registers.lldbinit`. FileCheck compares variable validity ranges and register locations at several addresses.

## Dependencies
Requires `lld`, `x86`, `llvm-mc`, `lld-link`, LLDB, FileCheck, and the companion LLDB command file. It depends on embedded CodeView symbol subsections in the assembly.

## Integration Points
Exercises NativePDB register-location parsing, CodeView-to-LLDB register mapping, variable live range construction, and `image lookup -v` reporting.

## Risks
The file records known wrong register numbers in a FIXME tied to an LLVM issue. Register numbering, image-base assumptions, or line/address range changes can make checks fail.

## Test/Build Signals
Passing means each queried address reports the expected line entry, symbol, live variables, valid ranges, and register/piece expressions. Local directives include: # REQUIRES: lld, x86; # RUN: llvm-mc -triple=x86_64-windows-msvc --filetype=obj %s > %t.obj; # RUN: lld-link /debug:full /nodefaultlib /entry:main %t.obj /out:%t.exe /base:0x140000000; # RUN: %lldb -f %t.exe -s \; # RUN:     %p/Inputs/local-variables-registers.lldbinit 2>&1 | FileCheck %s The file contains 151 CHECK-related assertion line(s).
