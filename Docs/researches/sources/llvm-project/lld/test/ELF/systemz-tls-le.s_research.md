# Research: sources/llvm-project/lld/test/ELF/systemz-tls-le.s

## Purpose
This lit regression test covers SystemZ TLS relocation model for `systemz-tls-le.s`. Source comments identify the scenario: NOREL: no relocations # TP offset for a is at 0x1002200 LE: lgrl %r1, 0x1002200. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-readelf`, `--check-prefix=NOREL`, `-objdump`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.align`, `.quad`, `.tbss`, `.globl`, `.zero`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-readelf`, `--check-prefix=NOREL`, `-objdump`, `--no-show-raw-insn`, `--check-prefix=LE`, `--section`, `--full-contents`, `--check-prefix=LE-DATA`.
- ELF sections or synthetic sections referenced: `.data.rel.ro`, `.tbss`.
- symbols, labels, or IR functions under test: `a`, `b`, `c`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o; ld.lld %t.o -o %t; llvm-readelf -r %t | FileCheck --check-prefix=NOREL %s; llvm-objdump -d --no-show-raw-insn %t | FileCheck --check-prefix=LE %s; ... (5 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `a`, `b`, `c`.
- FileCheck expectation groups include `NOREL`, `LE`, `LE-DATA`, `LE-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
