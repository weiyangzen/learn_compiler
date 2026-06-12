# Research: sources/llvm-project/lld/test/MachO/x86-64-reloc-unsigned.s

## Purpose
This Mach-O lit test covers x86_64 Mach-O relocation/stub behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, FileCheck, not, cat.
- Symbols/directives/data keys: .globl _main, _foo, _bar, .section __DATA,foo, _foo, .quad _bar, .section __DATA,bar, _bar, .quad _foo + 0x111111111, .section __DATA,baz, .quad L_.baz, L_.baz, _main.
- FileCheck/check prefixes: CHECK, CHECK-NEXT, NO-PIE, NO-PIE-EMPTY, NO-PIE-NEXT, PIE, PIE-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld -o %t %t.o; llvm-objdump --macho --rebase --full-contents %t | FileCheck %s; %lld -pie -o %t-pie %t.o; ... (9 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, FileCheck, not, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 9 RUN directive(s).
- FileCheck evidence: 9 representative local check line(s), prefixes CHECK, CHECK-NEXT, NO-PIE, NO-PIE-EMPTY, NO-PIE-NEXT, PIE.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 57 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld -o %t %t.o; llvm-objdump --macho --rebase --full-contents %t | FileCheck %s; %lld -pie -o %t-pie %t.o; ... (9 RUN directives total)
- Representative symbols/data:
  - `.globl _main, _foo, _bar`
  - `.section __DATA,foo`
  - `_foo`
  - `.quad _bar`
  - `.section __DATA,bar`
  - `_bar`
  - `.quad _foo + 0x111111111`
  - `.section __DATA,baz`
  - `.quad L_.baz`
  - `L_.baz`
- Representative checks:
  - `CHECK: Contents of section __DATA,foo:`
  - `CHECK-NEXT: 100001000 08100000 01000000`
  - `CHECK: Contents of section __DATA,bar:`
  - `CHECK-NEXT: 100001008 011000f0 11211111 02000000`
  - `PIE: Rebase table:`
  - `PIE-NEXT: segment section address type`
