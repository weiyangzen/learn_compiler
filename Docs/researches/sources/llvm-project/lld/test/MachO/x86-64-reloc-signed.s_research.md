# Research: sources/llvm-project/lld/test/MachO/x86-64-reloc-signed.s

## Purpose
This Mach-O lit test covers x86_64 Mach-O relocation/stub behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, FileCheck, not, rm, cat.
- Symbols/directives/data keys: .section __TEXT,__text, .globl _main, _main, _f, .section __TEXT,__not_text, .section __DATA,__data, .globl _s, _s, .section __DATA,__foo, L._s, .globl _t, _t, .quad 123.
- FileCheck/check prefixes: CHECK, CHECK-LABEL, CHECK-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; echo _t > %t.order; %lld -o %t -order_file %t.order %t.o; llvm-objdump --section-headers --syms -D %t | FileCheck %s

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, FileCheck, not, rm, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 4 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-LABEL, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 89 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; echo _t > %t.order; %lld -o %t -order_file %t.order %t.o; llvm-objdump --section-headers --syms -D %t | FileCheck %s
- Representative symbols/data:
  - `.section __TEXT,__text`
  - `.globl _main`
  - `_main`
  - `_f`
  - `.section __TEXT,__not_text`
  - `.section __DATA,__data`
  - `.globl _s`
  - `_s`
  - `.section __DATA,__foo`
  - `L._s`
- Representative checks:
  - `CHECK-LABEL: Sections:`
  - `CHECK: __foo {{[0-9a-f]+}} [[#%x,FOO:]] DATA`
  - `CHECK-LABEL: SYMBOL TABLE:`
  - `CHECK: [[#%x,S:]] g O __DATA,__data _s`
  - `CHECK-LABEL: Disassembly of section`
  - `CHECK: <_main>:`
