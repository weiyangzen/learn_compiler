# Research: sources/llvm-project/lld/test/ELF/weak-and-strong-undef.s

## Purpose
This lit regression test covers weak symbol resolution behavior for `weak-and-strong-undef.s`. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`.

## Important APIs/Data Structures
- assembler/source directives: `.long`, `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o; echo ".weak foo" | llvm-mc -filetype=obj -triple=x86_64-pc-linux - -o %t2.o; not ld.lld %t1.o %t2.o -o /dev/null 2>&1 | FileCheck %s; not ld.lld %t2.o %t1.o -o /dev/null 2>&1 | FileCheck %s`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
