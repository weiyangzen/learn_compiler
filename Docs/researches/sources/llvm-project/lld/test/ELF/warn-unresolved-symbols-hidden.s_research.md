# Research: sources/llvm-project/lld/test/ELF/warn-unresolved-symbols-hidden.s

## Purpose
This lit regression test covers linker warning diagnostics for `warn-unresolved-symbols-hidden.s`. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-z`, `--warn-unresolved-symbols`.

## Important APIs/Data Structures
- assembler/source directives: `.data`, `.quad`, `.hidden`, `.protected`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-z`, `--warn-unresolved-symbols`.
- ELF sections or synthetic sections referenced: `.data`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; not ld.lld -shared %t.o -o /dev/null -z defs --warn-unresolved-symbols 2>&1| FileCheck %s`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Diagnostic formatting, warning/error classification, source location reporting, and FileCheck-stable message text.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 2; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
