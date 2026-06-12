# Research: sources/llvm-project/lld/test/ELF/tls-mismatch.s

## Purpose
This lit regression test covers generic ELF TLS layout and relocation behavior for `tls-mismatch.s`. Source comments identify the scenario: # The TLS definition mismatches a non-TLS reference. # We fail to flag the STT_NOTYPE reference. This usually happens with hand-written # assembly because compiler-generated code properly sets symbol types.. The checked contract includes relocation or access forms such as `R_X86_64_TPOFF64`, `@GOTTPOFF`, `@TPOFF`, `TLS`, `GOT`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.tbss`, `.space`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--start-lib`, `--end-lib`, `--defsym`, `-pc-linux-gnu`, `-m`, `-i64`, `-f80`, `-n8`, `-S128`, `-as`, `-shared`, `-u`, `-readelf`, `-rs`, `--check-prefix=UNDEF`.
- relocation/symbol access forms: `R_X86_64_TPOFF64`, `@GOTTPOFF`, `@TPOFF`, `TLS`, `GOT`.
- ELF sections or synthetic sections referenced: `.tbss`.
- symbols, labels, or IR functions under test: `_start`, `tls1`, `tls2`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo 'movq tls1@GOTTPOFF(%rip), %rax' | llvm-mc -filetype=obj -triple=x86_64 - -o %t1.o; ld.lld %t1.o %t.o -o /dev/null; ld.lld %t.o %t1.o -o /dev/null; ... (20 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `tls1`, `tls2`.
- FileCheck expectation groups include `UNDEF`, `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`, `x86_64-pc-linux-gnu`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-as`, `FileCheck`, `not`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 20; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
