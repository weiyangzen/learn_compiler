# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/dissassemble-entry-point.s

## Purpose
Shell test for disassembling a Thumb entry point whose executable entry address has the low Thumb bit set.

## Important APIs/Data Structures
Defines `_start` in Thumb assembly and links with entry `0x8075` while disassembling the aligned range `0x8074` to `0x8080`.

## Control Flow
`llvm-mc` assembles a Thumb object, `ld.lld` links it at fixed text/image addresses with a Thumb entry point, and LLDB disassembles a fixed address range for FileCheck.

## Dependencies
Requires `lld`, `arm`, `llvm-mc`, `ld.lld`, LLDB, and FileCheck.

## Integration Points
Covers LLDB target entry-point handling and disassembler mode selection for ARM/Thumb addresses.

## Risks
Confusing the Thumb bit with the actual code address can disassemble from the wrong address or in the wrong instruction set mode.

## Test/Build Signals
Passing checks show the expected disassembly around `_start` from the fixed address range. Local directives include: # REQUIRES: lld, arm; # RUN: llvm-mc -triple=thumbv7-eabi %s -filetype=obj -o %t.o; # RUN: ld.lld %t.o -o %t --image-base=0x8000 --section-start=.text=0x8074 -e 0x8075 -s; # RUN: %lldb -x -b -o 'dis -s 0x8074 -e 0x8080' -- %t | FileCheck %s The file contains 3 CHECK-related assertion line(s).
