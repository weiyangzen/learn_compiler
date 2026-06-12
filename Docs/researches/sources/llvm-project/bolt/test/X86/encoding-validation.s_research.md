# Research: sources/llvm-project/bolt/test/X86/encoding-validation.s

## Purpose
Ensures instruction encoding validation does not symbolize operands in a way that changes byte encodings.

## Important APIs/Data Structures
The file contains `_start` with `movq foo(%rip), %rax` and a separate `foo` function; the important API surface is BOLT's `--check-encoding` validation path.

Source-level symbols observed: `_start`, `foo`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT runs with relocations and encoding checks. FileCheck asserts no `mismatching LLVM encoding detected` diagnostic appears.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates the X86 disassembler/printer used by BOLT's encoding validator with relocation-aware but non-symbolizing operand handling.

## Risks
A symbolizing disassembler could print `foo` before addresses are assigned, re-encode a different byte sequence, and report false mismatches.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-linux %s -o %t.o`
- `RUN: ld.lld %t.o -o %t.exe -q`
- `RUN: llvm-bolt %t.exe --relocs -o %t.out --check-encoding 2>&1 | FileCheck %s`

Representative check anchors:
- `CHECK-NOT: mismatching LLVM encoding detected`

