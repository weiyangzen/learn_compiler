# Research: sources/llvm-project/lld/test/ELF/warn-unresolved-symbols.s

## Purpose
This lit regression test covers linker warning diagnostics for `warn-unresolved-symbols.s`. Source comments identify the scenario: # The link should fail with an undef error by default # --error-unresolved-symbols should generate an error # --warn-unresolved-symbols should generate a warning. The checked contract includes relocation or access forms such as `@PLT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-check-prefix=ERRUND`, `--error-unresolved-symbols`, `--warn-unresolved-symbols`, `-check-prefix=WARNUND`, `-error-unresolved-symbols`, `-allow-empty`, `-check-prefix=NOERR`, `-shared`, `-warn-unresolved-symbols`, `-check-prefix=NOWARN`.
- relocation/symbol access forms: `@PLT`, `PLT`.
- symbols, labels, or IR functions under test: `_start`, `_shared`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o; not ld.lld %t1.o -o /dev/null 2>&1 | \; FileCheck -check-prefix=ERRUND %s; not ld.lld %t1.o -o /dev/null --error-unresolved-symbols 2>&1 | \; ... (19 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `_shared`.
- FileCheck expectation groups include `ERRUND`, `WARNUND`, `NOERR-NOT`, `NOWARN-NOT`.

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
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 19; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
