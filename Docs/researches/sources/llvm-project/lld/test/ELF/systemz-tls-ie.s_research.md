# Research: sources/llvm-project/lld/test/ELF/systemz-tls-ie.s

## Purpose
This lit regression test covers SystemZ TLS relocation model for `systemz-tls-ie.s`. Source comments identify the scenario: # With -pie we still have the R_390_RELATIVE for the data element, but all GOT # entries should be fully resolved without any remaining R_390_TLS_TPOFF. IE-REL: Relocation section '.rela.dyn' at offset {{.*}} contains 4 entries:. The checked contract includes relocation or access forms such as `R_390_RELATIVE`, `R_390_TLS_TPOFF`, `R_390_TLS_IE64`, `TLS`, `GOT`, `RELATIVE`.

## Important APIs/Data Structures
- assembler/source directives: `.data`, `.space`, `.section`, `.tbss`, `.globl`, `.zero`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-shared`, `-readelf`, `--check-prefix=IE-REL`, `-objdump`, `--no-show-raw-insn`, `--check-prefix=IE`, `--section`, `--full-contents`, `--check-prefix=IE-DATA`, `--check-prefix=NOREL`, `--check-prefix=LE`, `--check-prefix=LE-DATA`, `--check-prefix=LE-GOT`, `-pie`, `--check-prefix=PIE-REL`.
- relocation/symbol access forms: `R_390_RELATIVE`, `R_390_TLS_TPOFF`, `R_390_TLS_IE64`, `TLS`, `GOT`, `RELATIVE`.
- ELF sections or synthetic sections referenced: `.data`, `.tbss`.
- symbols, labels, or IR functions under test: `a`, `b`, `c`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o; ld.lld -shared %t.o -o %t.so; llvm-readelf -r %t.so | FileCheck --check-prefix=IE-REL %s; llvm-objdump -d --no-show-raw-insn %t.so | FileCheck --check-prefix=IE %s; ... (15 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `a`, `b`, `c`.
- FileCheck expectation groups include `IE-REL`, `IE`, `IE-DATA`, `NOREL`, `LE`, `LE-DATA`, `LE-GOT`, `PIE-REL`, `PIE`, `PIE-DATA`, `PIE-GOT`, `IE-NEXT`, `LE-NEXT`, `PIE-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 15; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
