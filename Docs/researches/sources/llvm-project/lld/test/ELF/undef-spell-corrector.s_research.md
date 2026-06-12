# Research: sources/llvm-project/lld/test/ELF/undef-spell-corrector.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `undef-spell-corrector.s`. Source comments identify the scenario: # Insert a character. # The spell corrector is enabled for the first two "undefined symbol" diagnostics. # Symbols defined in DSO can be suggested.. The checked contract is driven by options such as `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-abcd-abde.s`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-abcd-abde.s`, `-abcd-abde.o`, `-abcdd.s`, `-abcdd.o`, `-abcdee.s`, `-abcdee.o`, `--check-prefix=INSERT`, `-DFILE=test.o`, `--implicit-check-not=error`, `-shared`, `-DFILE=test.so`, `--check-prefix=SUBST`, `--check-prefix=DELETE`.
- symbols, labels, or IR functions under test: `_start`, `abcde`, `_Z3fooPKi`.
- embedded split-file inputs: `test.s`, `bcde-abcd-abde.s`, `bbcde-abcdd.s`, `aabcde-abcdee.s`, `bacde.s`, `_Z3fooPi.s`, `_Z3fooPKi-_Z3fooPi.s`, `_Z3FOOPKi.s`, `_Z3fooPKi-_Z3FOOPKi.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64 test.s -o test.o; llvm-mc -filetype=obj -triple=x86_64 bcde-abcd-abde.s -o bcde-abcd-abde.o; llvm-mc -filetype=obj -triple=x86_64 bbcde-abcdd.s -o bbcde-abcdd.o; ... (20 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `abcde`, `_Z3fooPKi`.
- FileCheck expectation groups include `INSERT`, `INSERT-NEXT`, `SUBST`, `SUBST-NEXT`, `DELETE`, `DELETE-NEXT`, `TRANSPOSE`, `TRANSPOSE-NEXT`, `CONST`, `CONST-NEXT`, `CASE`, `CASE-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `split-file`, `rm`, `cd`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 20; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
