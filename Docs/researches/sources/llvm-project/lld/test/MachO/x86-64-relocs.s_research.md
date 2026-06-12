# Research: sources/llvm-project/lld/test/MachO/x86-64-relocs.s

## Purpose
This Mach-O lit test covers x86_64 Mach-O relocation/stub behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, FileCheck, cat.
- Symbols/directives/data keys: .section __TEXT,__text, .globl _main, _f, _g, _main, _g, _f, .section __TEXT,__branch_target, L_.branch_target, _local, .quad 123, L_.private, .section __DATA,__const, L_.ptr_1, .quad L_.private, L_.ptr_2.
- FileCheck/check prefixes: CHECK, CHECK-DAG, CHECK-LABEL, CHECK-NEXT, NONPCREL, NONPCREL-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld -lSystem -o %t %t.o; llvm-objdump --no-print-imm-hex --section-headers --syms -d %t | FileCheck %s; llvm-objdump --section=__const --full-contents %t | FileCheck %s --check-prefix=NONPCREL

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, FileCheck, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 4 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-DAG, CHECK-LABEL, CHECK-NEXT, NONPCREL, NONPCREL-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 81 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld -lSystem -o %t %t.o; llvm-objdump --no-print-imm-hex --section-headers --syms -d %t | FileCheck %s; llvm-objdump --section=__const --full-contents %t | FileCheck %s --check-prefix=NONPCREL
- Representative symbols/data:
  - `.section __TEXT,__text`
  - `.globl _main, _f, _g`
  - `_main`
  - `_g`
  - `_f`
  - `.section __TEXT,__branch_target`
  - `L_.branch_target`
  - `_local`
  - `.quad 123`
  - `L_.private`
- Representative checks:
  - `CHECK-LABEL: Sections:`
  - `CHECK: __branch_target {{[0-9a-z]+}} [[#%x, BRANCH_SECT:]]`
  - `CHECK: __data {{[0-9a-z]+}} [[#%x, DATA_ADDR:]]`
  - `CHECK-LABEL: SYMBOL TABLE:`
  - `CHECK-DAG: [[#%x, F_ADDR:]] {{.*}} _f`
  - `CHECK-DAG: [[#%x, G_ADDR:]] {{.*}} _g`
