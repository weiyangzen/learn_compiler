# Research: sources/llvm-project/lld/test/ELF/x86-64-reloc-tpoff32-error.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-reloc-tpoff32-error.s`. The checked contract includes relocation or access forms such as `R_X86_64_TPOFF32`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.section`, `.tbss`, `.zero`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--implicit-check-not=error`.
- relocation/symbol access forms: `R_X86_64_TPOFF32`.
- ELF sections or synthetic sections referenced: `.tbss`.
- symbols, labels, or IR functions under test: `_start`, `a`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t; not ld.lld %t -o /dev/null 2>&1 | FileCheck %s --implicit-check-not=error:`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `a`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Generic and target-specific TLS lowering: TLS segment creation, GOT/TLS entries, static TLS offsets, relocatable output, and model-specific diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 2; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
