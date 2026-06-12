# Research: sources/llvm-project/bolt/test/X86/fptr-addend-pcrel.s

## Purpose
Checks recognition and printing of a PC-relative function pointer reference with a negative addend.

## Important APIs/Data Structures
The fixture has `_start` calling `foo`; inside `foo` the instruction `leaq foo-1(%rip), %rax` creates the key relocation/addend case.

Source-level symbols observed: `_start`, `foo`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT disassembly for `foo` must preserve `foo-1(%rip)` rather than attributing the address to the previous function plus a positive addend.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates symbol lookup by address, addend handling, relocation-mode disassembly, and function boundary awareness.

## Risks
Misattribution would affect any analysis that relies on the referenced function symbol, especially near adjacent function boundaries.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-linux %s -o %t.o`
- `RUN: llvm-strip --strip-unneeded %t.o`
- `RUN: ld.lld %t.o -o %t.exe -q`
- `RUN: llvm-bolt %t.exe --relocs -o %t.null --print-only=foo --print-disasm \`
- `RUN:   | FileCheck %s`

Representative check anchors:
- `CHECK: leaq    foo-1(%rip), %rax`

