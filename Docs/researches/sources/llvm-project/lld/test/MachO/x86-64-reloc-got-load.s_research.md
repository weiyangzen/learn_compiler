# Research: sources/llvm-project/lld/test/MachO/x86-64-reloc-got-load.s

## Purpose
This Mach-O lit test covers x86_64 Mach-O relocation/stub behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, FileCheck, rm, cat.
- Symbols/directives/data keys: .globl _main, _foo, _main, _foo.
- FileCheck/check prefixes: CHECK.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld -o %t %t.o; llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t | FileCheck %s

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, FileCheck, rm, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 3 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes CHECK.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 19 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld -o %t %t.o; llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t | FileCheck %s
- Representative symbols/data:
  - `.globl _main, _foo`
  - `_main`
  - `_foo`
- Representative checks:
  - `CHECK: leaq [[#]](%rip), %rax ## {{.*}} <_foo>`
