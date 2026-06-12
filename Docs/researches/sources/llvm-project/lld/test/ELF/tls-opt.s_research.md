# Research: sources/llvm-project/lld/test/ELF/tls-opt.s

## Purpose
This lit regression test covers generic ELF TLS layout and relocation behavior for `tls-opt.s`. Source comments identify the scenario: NORELOC: Relocations [ DISASM: <_start>: DISASM: <_DTPOFF64_1>:. The checked contract includes relocation or access forms such as `@GOTTPOFF`, `@PLT`, `@DTPOFF`, `GOT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.type`, `.section`, `.tbss`, `.globl`, `.align`, `.long`, `.size`, `.text`, `.byte`, `.word`, `.quad`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-readobj`, `--check-prefix=NORELOC`, `-objdump`, `--no-print-imm-hex`, `--no-show-raw-insn`, `--check-prefix=DISASM`.
- relocation/symbol access forms: `@GOTTPOFF`, `@PLT`, `@DTPOFF`, `GOT`, `PLT`.
- ELF sections or synthetic sections referenced: `.tbss`, `.text`.
- symbols, labels, or IR functions under test: `tls0`, `tls1`, `_start`, `_DTPOFF64_1`, `_DTPOFF64_2`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; ld.lld %t.o -o %t1; llvm-readobj -r %t1 | FileCheck --check-prefix=NORELOC %s; llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t1 | FileCheck --check-prefix=DISASM %s`.
- Assembly or IR execution shape is represented by labels/functions: `tls0`, `tls1`, `_start`, `_DTPOFF64_1`, `_DTPOFF64_2`.
- FileCheck expectation groups include `NORELOC`, `DISASM`, `NORELOC-NEXT`, `DISASM-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
