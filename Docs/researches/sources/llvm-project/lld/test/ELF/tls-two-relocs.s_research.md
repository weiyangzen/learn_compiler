# Research: sources/llvm-project/lld/test/ELF/tls-two-relocs.s

## Purpose
This lit regression test covers generic ELF TLS layout and relocation behavior for `tls-two-relocs.s`. Source comments identify the scenario: Check that we handle two gd relocations to the same symbol.. The checked contract includes relocation or access forms such as `R_X86_64_DTPMOD64`, `R_X86_64_DTPOFF64`, `R_X86_64_JUMP_SLOT`, `@TLSGD`, `@PLT`, `TLS`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--hash-style=sysv`, `-shared`, `-readobj`.
- relocation/symbol access forms: `R_X86_64_DTPMOD64`, `R_X86_64_DTPOFF64`, `R_X86_64_JUMP_SLOT`, `@TLSGD`, `@PLT`, `TLS`, `PLT`, `JUMP_SLOT`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t; ld.lld --hash-style=sysv %t -o %tout -shared; llvm-readobj -r %tout | FileCheck %s`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 9.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
