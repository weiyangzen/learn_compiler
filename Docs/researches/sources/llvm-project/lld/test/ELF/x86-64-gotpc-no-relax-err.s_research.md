# Research: sources/llvm-project/lld/test/ELF/x86-64-gotpc-no-relax-err.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-gotpc-no-relax-err.s`. Source comments identify the scenario: # Test diagnostics for unrelaxed GOTPCRELX overflows. In addition, test that there is no # `>>> defined in` for linker synthesized __stop_* symbols (there is no # associated file or linker script line number).. The checked contract includes relocation or access forms such as `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `R_X86_64_CODE_4_GOTPCRELX`, `@GOTPCREL`, `GOT`, `GOTPC`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.text`.
- linker and tool options: `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `--no-relax`, `-T`, `--implicit-check-not=error`.
- relocation/symbol access forms: `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `R_X86_64_CODE_4_GOTPCRELX`, `@GOTPCREL`, `GOT`, `GOTPC`.
- ELF sections or synthetic sections referenced: `data`, `.text`, `.got`.
- embedded split-file inputs: `a.s`, `lds`.

## Control Flow
- Lit drives the test through: `split-file %s %t; llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o; not ld.lld --no-relax -T %t/lds %t/a.o -o /dev/null 2>&1 | FileCheck %s --implicit-check-not=error:`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `split-file`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 8.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
