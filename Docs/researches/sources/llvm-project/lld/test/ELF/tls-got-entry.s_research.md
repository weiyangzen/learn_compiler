# Research: sources/llvm-project/lld/test/ELF/tls-got-entry.s

## Purpose
This lit regression test covers generic ELF TLS layout and relocation behavior for `tls-got-entry.s`. The checked contract includes relocation or access forms such as `R_X86_64_TPOFF64`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.byte`, `.word`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-got-entry.s`, `-shared`, `-readobj`.
- relocation/symbol access forms: `R_X86_64_TPOFF64`.
- symbols, labels, or IR functions under test: `_start`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/tls-got-entry.s -o %tso.o; ld.lld -shared %tso.o -o %t.so; ld.lld %t.o %t.so -o %t1; ... (5 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/tls-got-entry.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 5.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
