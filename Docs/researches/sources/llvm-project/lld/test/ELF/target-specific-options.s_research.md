# Research: sources/llvm-project/lld/test/ELF/target-specific-options.s

## Purpose
This lit regression test covers ELF linker regression behavior for `target-specific-options.s`. Source comments identify the scenario: ERR-ARM: error: --fix-cortex-a8 is only supported on ARM targets ERR-ARM: error: --fix-cortex-a53-843419 is only supported on AArch64 ERR-BE8: error: --be8 is only supported on ARM targets. The checked contract is driven by options such as `-rf`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `--fix-cortex-a8`, `--fix-cortex-a53-843419`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-rf`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `--fix-cortex-a8`, `--fix-cortex-a53-843419`, `--check-prefix=ERR-ARM`, `--be8`, `--check-prefix=ERR-BE8`, `--execute-only`, `-z`, `-plt`, `-bti`, `-report=error`, `-report-dynamic=error`, `--check-prefix=CHECK-AARCH64`, `--relax-gp`, `-unlabeled-report=warning`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `rm -rf %t && mkdir %t && cd %t; llvm-mc -filetype=obj -triple=x86_64 %s -o a.o; not ld.lld a.o --fix-cortex-a8 --fix-cortex-a53-843419 2>&1 | FileCheck %s --check-prefix=ERR-ARM; not ld.lld a.o --be8 2>&1 | FileCheck %s --check-prefix=ERR-BE8; ... (18 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `ERR-ARM`, `ERR-BE8`, `CHECK-AARCH64`, `CHECK-AARCH64-NEXT`, `ERR-RISCV`, `ERR-RISCV-NEXT`, `ERR-PPC64`, `ERR-EXECUTE-ONLY`, `ERR-EXECUTE-ONLY-INVALID`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `rm`, `mkdir`, `cd`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.

## Test/Build Signals
- RUN lines: 18; FileCheck/expectation lines mentioning CHECK: 8.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
