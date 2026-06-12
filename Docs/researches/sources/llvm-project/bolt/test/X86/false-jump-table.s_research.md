# Research: sources/llvm-project/bolt/test/X86/false-jump-table.s

## Purpose
Guards against misclassifying a confusing data reference as a valid jump table.

## Important APIs/Data Structures
Function `inc_dup` loads a real PIC jump-table base and also has nearby string-address loads; `.rodata` contains strings plus `.L4` jump-table offsets.

Source-level symbols observed: `inc_dup`, `main`.

Relevant sections/directives observed: `.rodata`, `.note.GNU-stack`.

## Control Flow
BOLT prints the CFG for `inc_dup`; FileCheck expects the indirect jump to remain `UNKNOWN CONTROL FLOW` rather than becoming a claimed jump table.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates BOLT jump-table detection, CFG construction, and X86 RIP-relative address analysis.

## Risks
Overeager detection can invent successors from false references, corrupt CFG recovery, and affect later block layout.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown \`
- `RUN:   %s -o %t.o`
- `RUN: %clang %cflags %t.o -o %t.exe -Wl,-q`
- `RUN: llvm-bolt %t.exe --print-cfg \`
- `RUN:    --print-only=inc_dup -o %t.out | FileCheck %s`

Representative check anchors:
- `CHECK: leaq    "JUMP_TABLE{{.*}}"(%rip), %rdx`
- `CHECK: leaq    {{.*}}(%rip), %rdx`
- `CHECK: jmpq    *%rax # UNKNOWN CONTROL FLOW`

