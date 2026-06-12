# Research: sources/llvm-project/lld/test/ELF/wrap.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap.s`. Source comments identify the scenario: SYM1: Name: foo SYM2: Name: __wrap_foo. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-wrap`, `-objdump`, `--print-imm-hex`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-wrap`, `-objdump`, `--print-imm-hex`, `--wrap`, `-wrap=nosuchsym`, `-readobj`, `--symbols`, `--check-prefix=SYM1`, `--check-prefix=SYM2`, `--check-prefix=SYM3`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/wrap.s -o %t2; ld.lld -o %t3 %t %t2 -wrap foo -wrap nosuchsym; llvm-objdump -d --print-imm-hex %t3 | FileCheck %s; ... (12 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `SYM1`, `SYM2`, `SYM3`, `SYM1-NEXT`, `SYM2-NEXT`, `SYM3-NOT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/wrap.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 12; FileCheck/expectation lines mentioning CHECK: 4.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
