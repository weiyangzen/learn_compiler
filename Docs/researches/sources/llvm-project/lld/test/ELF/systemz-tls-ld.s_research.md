# Research: sources/llvm-project/lld/test/ELF/systemz-tls-ld.s

## Purpose
This lit regression test covers SystemZ TLS relocation model for `systemz-tls-ld.s`. Source comments identify the scenario: LD-REL: Relocation section '.rela.dyn' at offset {{.*}} contains 1 entries: LD-REL: 00000000000024f8 0000000000000036 R_390_TLS_DTPMOD 0 # _GLOBAL_OFFSET_TABLE is at 0x24e0. The checked contract includes relocation or access forms such as `R_390_TLS_DTPMOD`, `@PLT`, `@TLSLDM`, `@DTPOFF`, `TLS`, `GOT`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.align`, `.quad`, `.tbss`, `.globl`, `.zero`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-shared`, `-readelf`, `--check-prefix=LD-REL`, `-objdump`, `--no-show-raw-insn`, `--check-prefix=LD`, `--section`, `--full-contents`, `--check-prefix=LD-DATA`, `-readobj`, `-x.debug_info`, `--check-prefix=DEBUG-INFO`, `--check-prefix=NOREL`, `--check-prefix=LE`, `--check-prefix=LE-DATA`.
- relocation/symbol access forms: `R_390_TLS_DTPMOD`, `@PLT`, `@TLSLDM`, `@DTPOFF`, `TLS`, `GOT`, `PLT`.
- ELF sections or synthetic sections referenced: `.data.rel.ro`, `.tbss`, `.debug_info`.
- symbols, labels, or IR functions under test: `a`, `b`, `c`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o; ld.lld -shared %t.o -o %t.so; llvm-readelf -r %t.so | FileCheck --check-prefix=LD-REL %s; llvm-objdump -d --no-show-raw-insn %t.so | FileCheck --check-prefix=LD %s; ... (11 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `a`, `b`, `c`.
- FileCheck expectation groups include `LD-REL`, `LD`, `LD-DATA`, `DEBUG-INFO`, `NOREL`, `LE`, `LE-DATA`, `LD-NEXT`, `LE-NEXT`, `DEBUG-INFO-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 11; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
