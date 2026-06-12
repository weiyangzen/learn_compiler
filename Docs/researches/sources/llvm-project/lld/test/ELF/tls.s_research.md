# Research: sources/llvm-project/lld/test/ELF/tls.s

## Purpose
This lit regression test covers generic ELF TLS layout and relocation behavior for `tls.s`. Source comments identify the scenario: / Reject local-exec TLS relocations for -shared, regardless of the preemptibility. ERR: error: relocation R_X86_64_TPOFF32 against a cannot be used with -shared 0x2021F4 = TBSS_ADDR + 4. The checked contract includes relocation or access forms such as `R_X86_64_TPOFF32`, `TLS`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.section`, `.tbss`, `.long`, `.tdata`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-readobj`, `-l`, `--symbols`, `-objdump`, `--no-print-imm-hex`, `--check-prefix=DIS`, `-shared`, `--check-prefix=ERR`, `-Bsymbolic`.
- relocation/symbol access forms: `R_X86_64_TPOFF32`, `TLS`.
- ELF sections or synthetic sections referenced: `.tbss`, `.tdata`, `.thread_bss`, `.thread_data`.
- symbols, labels, or IR functions under test: `_start`, `a`, `b`, `c`, `d`.
- TLS structures include `.tdata`/`.tbss`, GOT TLS slots, dynamic TLS relocations, and model-specific code sequences.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t; ld.lld %t -o %tout; llvm-readobj -S -l --symbols %tout | FileCheck %s; llvm-objdump --no-print-imm-hex -d %tout | FileCheck %s --check-prefix=DIS; ... (6 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `a`, `b`, `c`, `d`.
- FileCheck expectation groups include `DIS`, `ERR`, `ERR-NEXT`, `ERR-EMPTY`, `CHECK`, `CHECK-NEXT`, `DIS-EMPTY`, `DIS-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `not`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- TLS model relaxation and static TLS offset computation depend on output type, symbol preemptibility, and section ordering.

## Test/Build Signals
- RUN lines: 6; FileCheck/expectation lines mentioning CHECK: 123.
- Negative-link coverage: yes; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
