# Research: sources/llvm-project/lld/test/MachO/undef-spell-corrector.s

## Purpose
This Mach-O lit test covers undefined-symbol diagnostics, spelling corrections, and C++/C hints. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, FileCheck, not, split-file, rm.
- Symbols/directives/data keys: .globl _main, abcde, __Z3fooPKi, _main, abcde, __Z3fooPKi, .section __DWARF,__debug_aranges,regular,debug, ltmp1.
- FileCheck/check prefixes: CASE, CASE-NEXT, CONST, CONST-NEXT, DELETE, DELETE-NEXT, INSERT, INSERT-NEXT, INSERT-NOT, SUBST, SUBST-NEXT, TRANSPOSE, ... .
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t && split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/bcde-abcd-abde.s -o %t/bcde-abcd-abde.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/bbcde-abcdd.s -o %t/bbcde-abcdd.o; ... (20 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, FileCheck, not, split-file, rm.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Undefined-symbol tests depend on both linker policy and diagnostic wording/hints.

## Test/Build Signals
- Run with lit; this file has 20 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CASE, CASE-NEXT, CONST, CONST-NEXT, DELETE, DELETE-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 118 lines.
- Split-file markers: #--- test.s, #--- bcde-abcd-abde.s, #--- bbcde-abcdd.s, #--- aabcde-abcdee.s, #--- bacde.s, #--- __Z3fooPi.s, #--- __Z3fooPKi-__Z3fooPi.s, #--- __Z3FOOPKi.s.
- Command summary: rm -rf %t && split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/bcde-abcd-abde.s -o %t/bcde-abcd-abde.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/bbcde-abcdd.s -o %t/bbcde-abcdd.o; ... (20 RUN directives total)
- Representative symbols/data:
  - `.globl _main, abcde, __Z3fooPKi`
  - `_main`
  - `abcde`
  - `__Z3fooPKi`
  - `.section __DWARF,__debug_aranges,regular,debug`
  - `ltmp1`
- Representative checks:
  - `INSERT: error: undefined symbol: abde`
  - `INSERT-NEXT: >>> referenced by {{.*}}`
  - `INSERT-NEXT: >>> did you mean: abcde`
  - `INSERT-NEXT: >>> defined in: [[FILE]]`
  - `INSERT: error: undefined symbol: abcd`
  - `INSERT: error: undefined symbol: bcde`
