# Research: sources/llvm-project/lld/test/ELF/tls-relocatable.s

## Purpose
This lit regression test covers generic ELF TLS layout and relocation behavior for `tls-relocatable.s`. The checked contract includes relocation or access forms such as `TLS`.

## Important APIs/Data Structures
- assembler/source directives: `.type`, `.section`, `.tdata`, `.globl`, `.long`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=i686-pc-linux`, `-shared`, `-readobj`, `--symbols`.
- relocation/symbol access forms: `TLS`.
- ELF sections or synthetic sections referenced: `.tdata`.
- symbols, labels, or IR functions under test: `tls0`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=i686-pc-linux %s -o %t.o; ld.lld %t.o -r -o %tr.o; ld.lld %tr.o -shared -o %t1; llvm-readobj --symbols %t1 | FileCheck %s`.
- Assembly or IR execution shape is represented by labels/functions: `tls0`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `i686-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 9.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
