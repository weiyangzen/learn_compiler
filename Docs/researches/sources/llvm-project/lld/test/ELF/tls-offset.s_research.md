# Research: sources/llvm-project/lld/test/ELF/tls-offset.s

## Purpose
This lit regression test covers generic ELF TLS layout and relocation behavior for `tls-offset.s`. Source comments identify the scenario: Test that .tbss doesn't show up in the offset or in the address. If this gets out of sync what we get a runtime is different from what the section table says.. The checked contract includes relocation or access forms such as `TLS`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.section`, `.tdata`, `.align`, `.long`, `.tbss`, `.zero`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-readobj`, `--check-prefixes=CHECK,CHECK1`, `-T`, `--check-prefixes=CHECK,CHECK2`.
- relocation/symbol access forms: `TLS`.
- ELF sections or synthetic sections referenced: `.tdata`, `.tbss`, `.data.rel.ro`.
- symbols, labels, or IR functions under test: `_start`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t; ld.lld %t -o %tout; llvm-readobj -S %tout | FileCheck --check-prefixes=CHECK,CHECK1 %s; echo "SECTIONS { \; ... (13 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK1`, `CHECK2`, `CHECK-NEXT`, `CHECK1-NEXT`, `CHECK2-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 13; FileCheck/expectation lines mentioning CHECK: 35.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
