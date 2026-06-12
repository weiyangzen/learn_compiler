# Research: sources/llvm-project/lld/test/ELF/undef-suggest-extern-c2.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `undef-suggest-extern-c2.s`. Source comments identify the scenario: # The definition is mangled while the reference is not, suggest an arbitrary # C++ overload. # Check that we can suggest a local definition.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `--implicit-check-not=`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--implicit-check-not=`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo '.globl _Z3fooi; _Z3fooi:' | llvm-mc -filetype=obj -triple=x86_64 - -o %t1.o; not ld.lld %t.o %t1.o -o /dev/null 2>&1 | FileCheck %s; echo '_Z3fooi: call foo' | llvm-mc -filetype=obj -triple=x86_64 - -o %t2.o; ... (7 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 7; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
