# Research: sources/llvm-project/lld/test/ELF/undef-suggest-extern-c.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `undef-suggest-extern-c.s`. Source comments identify the scenario: # The reference is mangled while the definition is not, suggest a missing # extern "C". # Don't suggest for nested names like F::foo() and foo::foo().. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `--implicit-check-not=`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--implicit-check-not=`.
- symbols, labels, or IR functions under test: `_start`, `foo`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo 'call _Z3fooi' | llvm-mc -filetype=obj -triple=x86_64 - -o %t1.o; not ld.lld %t.o %t1.o -o /dev/null 2>&1 | FileCheck %s; echo 'call _ZN1F3fooEv; call _ZN3fooC1Ev' | llvm-mc -filetype=obj -triple=x86_64 - -o %t2.o; ... (5 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `foo`.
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
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
