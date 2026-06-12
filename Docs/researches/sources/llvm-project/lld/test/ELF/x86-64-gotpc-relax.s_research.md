# Research: sources/llvm-project/lld/test/ELF/x86-64-gotpc-relax.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-gotpc-relax.s`. Source comments identify the scenario: # Test R_X86_64_GOTPCRELX and R_X86_64_REX_GOTPCRELX/R_X86_64_CODE_4_GOTPCRELX GOT optimization. # --no-relax disables GOT optimization. # In our implementation, .got is retained even if all GOT-generating relocations are optimized.. The checked contract includes relocation or access forms such as `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `R_X86_64_CODE_4_GOTPCRELX`, `R_X86_64_IRELATIVE`, `@GOTPCREL`, `GOT`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`, `.type`, `.hidden`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--no-apply-dynamic-relocs`, `-readelf`, `-x`, `--check-prefixes=CHECK,NOAPPLY`, `--apply-dynamic-relocs`, `--check-prefixes=CHECK,APPLY`, `-objdump`, `--no-print-imm-hex`, `--check-prefix=DISASM`, `--no-relax`, `--check-prefix=NORELAX`.
- relocation/symbol access forms: `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `R_X86_64_CODE_4_GOTPCRELX`, `R_X86_64_IRELATIVE`, `@GOTPCREL`, `GOT`, `GOTPC`, `IRELATIVE`, `RELATIVE`.
- ELF sections or synthetic sections referenced: `.text`.
- symbols, labels, or IR functions under test: `foo`, `hid`, `ifunc`, `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; ld.lld %t.o -o %t1 --no-apply-dynamic-relocs; llvm-readelf -S -r -x .got.plt %t1 | FileCheck --check-prefixes=CHECK,NOAPPLY %s; ld.lld %t.o -o %t1 --apply-dynamic-relocs; ... (9 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`, `hid`, `ifunc`, `_start`.
- FileCheck expectation groups include `CHECK`, `NOAPPLY`, `APPLY`, `DISASM`, `NORELAX`, `CHECK-NEXT`, `RELOC-LABEL`, `CHECK-LABEL`, `NOAPPLY-NEXT`, `APPLY-NEXT`, `DISASM-EMPTY`, `DISASM-NEXT`, `NORELAX-LABEL`, `NORELAX-COUNT-12`, `NORELAX-COUNT-6`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 9; FileCheck/expectation lines mentioning CHECK: 6.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
