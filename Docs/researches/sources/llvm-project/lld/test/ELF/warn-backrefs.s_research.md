# Research: sources/llvm-project/lld/test/ELF/warn-backrefs.s

## Purpose
This lit regression test covers linker warning diagnostics for `warn-backrefs.s`. Source comments identify the scenario: # A forward reference is accepted by a traditional Unix linker. # A backward reference from %t1.o to %t2.a # Warn unless the archive is excluded by --warn-backrefs-exclude. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-f`, `-ar`, `-shared`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-f`, `-ar`, `-shared`, `--fatal-warnings`, `--warn-backrefs`, `--start-lib`, `--end-lib`, `--no-warn-backrefs`, `--warn-backrefs-exclude=`, `--warn-backrefs-exclude`, `--warn-backrefs-exclude=not_exist`, `--start-group`, `--end-group`, `--check-prefix=OBJECT`, `-m`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t1.o; echo '.globl foo; foo:' | llvm-mc -filetype=obj -triple=x86_64 - -o %t2.o; rm -f %t2.a; llvm-ar rcs %t2.a %t2.o; ... (58 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `OBJECT`, `COMM`, `INVALID`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `not`, `rm`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Diagnostic formatting, warning/error classification, source location reporting, and FileCheck-stable message text.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 58; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
