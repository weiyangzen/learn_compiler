# Research: sources/llvm-project/lld/test/ELF/undef.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `undef.s`. Source comments identify the scenario: Show that all line table problems are mentioned as soon as the object's line information is requested, even if that particular part of the line information is not currently required. Also show that the warnings are only printed once.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-debug.s`, `-bad-debug.s`, `-debug2.s`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-debug.s`, `-bad-debug.s`, `-debug2.s`, `-f`, `-ar`, `--threads=1`, `--implicit-check-not=`, `-pie`, `-no-demangle`, `-check-prefix=NO-DEMANGLE`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/undef.s -o %t2.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/undef-debug.s -o %t3.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/undef-bad-debug.s -o %t4.o; ... (13 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `NO-DEMANGLE`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `not`, `rm`.
- external fixture inputs referenced: `%p/Inputs/undef.s`, `%p/Inputs/undef-debug.s`, `%p/Inputs/undef-bad-debug.s`, `%p/Inputs/undef-debug2.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 13; FileCheck/expectation lines mentioning CHECK: 53.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
