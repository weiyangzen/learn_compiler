# Research: sources/llvm-project/lld/test/ELF/wrap-plt.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-plt.s`. Source comments identify the scenario: / Test we correctly wrap PLT calls. DISASM: <_start>:. The checked contract includes relocation or access forms such as `R_X86_64_JUMP_SLOT`, `PLT`, `JUMP_SLOT`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-wrap`, `-shared`, `-readobj`, `-objdump`, `--check-prefix=DISASM`.
- relocation/symbol access forms: `R_X86_64_JUMP_SLOT`, `PLT`, `JUMP_SLOT`.
- symbols, labels, or IR functions under test: `foo`, `__wrap_foo`, `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t; ld.lld -o %t2 %t -wrap foo -shared; llvm-readobj -S -r %t2 | FileCheck %s; llvm-objdump -d %t2 | FileCheck --check-prefix=DISASM %s`.
- Assembly or IR execution shape is represented by labels/functions: `foo`, `__wrap_foo`, `_start`.
- FileCheck expectation groups include `DISASM`, `CHECK`, `CHECK-NEXT`, `DISASM-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 7.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
