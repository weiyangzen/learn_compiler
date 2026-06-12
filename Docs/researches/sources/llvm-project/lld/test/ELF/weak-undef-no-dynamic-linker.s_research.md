# Research: sources/llvm-project/lld/test/ELF/weak-undef-no-dynamic-linker.s

## Purpose
This lit regression test covers weak symbol resolution behavior for `weak-undef-no-dynamic-linker.s`. Source comments identify the scenario: # With static PIE (whether or not --no-dynamic-linker is specified), don't # emit undefined weak symbols to .dynsym . This suppresses relocations.. The checked contract includes relocation or access forms such as `@GOTPCREL`, `GOT`, `GOTPC`.

## Important APIs/Data Structures
- assembler/source directives: `.weak`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-pie`, `-readobj`, `--dyn-syms`, `--check-prefix=NO`, `--no-dynamic-linker`.
- relocation/symbol access forms: `@GOTPCREL`, `GOT`, `GOTPC`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld -pie %t.o -o %t; llvm-readobj --dyn-syms %t | FileCheck --check-prefix=NO %s; ld.lld -pie --no-dynamic-linker %t.o -o %t; ... (5 RUN lines total)`.
- FileCheck expectation groups include `NO`, `NO-NOT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
