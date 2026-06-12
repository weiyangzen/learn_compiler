# Research: sources/llvm-project/lld/test/ELF/undefined-glob.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `undefined-glob.s`. Source comments identify the scenario: FOO-STAR: foo1 FOO-STAR: foo2 FOO-STAR: foo32. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-f`, `-ar`, `-nm`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-f`, `-ar`, `-nm`, `--check-prefix=NO-OPT`, `--undefined-glob`, `-readobj`, `--symbols`, `--check-prefix=FOO1`, `--check-prefix=FOO-STAR`, `--check-prefix=FOO-Q`, `--check-prefix=FOO13`, `-check-prefix=BAD-PATTERN`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `echo '.globl foo1; foo1:' | \; llvm-mc -filetype=obj -triple=x86_64-unknown-linux - -o %t1.o; echo '.globl foo2; foo2:' | \; llvm-mc -filetype=obj -triple=x86_64-unknown-linux - -o %t2.o; ... (23 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `NO-OPT`, `NO-OPT-NOT`, `FOO1`, `FOO1-NOT`, `FOO-STAR`, `FOO-STAR-NOT`, `FOO-Q`, `FOO-Q-NOT`, `FOO13`, `FOO13-NOT`, `BAD-PATTERN`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-ar`, `FileCheck`, `not`, `llvm-nm`, `rm`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 23; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
