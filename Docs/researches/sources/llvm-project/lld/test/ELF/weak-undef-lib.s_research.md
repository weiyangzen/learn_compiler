# Research: sources/llvm-project/lld/test/ELF/weak-undef-lib.s

## Purpose
This lit regression test covers weak symbol resolution behavior for `weak-undef-lib.s`. Source comments identify the scenario: STATICPIE: Symbol table '.dynsym' contains 1 # -u specifies a STB_DEFAULT undefined symbol, so the definition from %t2.o is CHECK-U: Name: foo. The checked contract includes relocation or access forms such as `@PLT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.weak`, `.data`, `.quad`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--start-lib`, `-readobj`, `--dyn-syms`, `-pie`, `-readelf`, `--check-prefix=STATICPIE`, `--no-dynamic-linker`, `-u`, `--syms`, `--check-prefix=CHECK-U`, `--check-prefix=CHECK-UERR`.
- relocation/symbol access forms: `@PLT`, `PLT`.
- ELF sections or synthetic sections referenced: `.data`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o; printf '.globl foo\nfoo: ret' | \; llvm-mc -filetype=obj -triple=x86_64-pc-linux - -o %t2.o; ld.lld -shared -o %t.so %t1.o --start-lib %t2.o; ... (12 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- FileCheck expectation groups include `STATICPIE`, `CHECK`, `CHECK-NEXT`, `CHECK-U`, `CHECK-U-SAME`, `CHECK-UERR`, `CHECK-UERR-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `FileCheck`, `not`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 12; FileCheck/expectation lines mentioning CHECK: 14.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
