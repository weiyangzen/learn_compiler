# Research: sources/llvm-project/lld/test/ELF/warnings.s

## Purpose
This lit regression test covers linker warning diagnostics for `warnings.s`. Source comments identify the scenario: ERR: multiple common of # --no-warnings/-w suppresses warnings and cancel --fatal-warnings.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-common.s`, `--warn-common`, `-check-prefix=ERR`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.type`, `.comm`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-common.s`, `--warn-common`, `-check-prefix=ERR`, `--fatal-warnings`, `--no-warnings`, `-w`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/warn-common.s -o %t2.o; ld.lld --warn-common %t1.o %t2.o -o /dev/null 2>&1 | \; FileCheck -check-prefix=ERR %s; ... (8 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `ERR`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- external fixture inputs referenced: `%p/Inputs/warn-common.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Diagnostic formatting, warning/error classification, source location reporting, and FileCheck-stable message text.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 8; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
