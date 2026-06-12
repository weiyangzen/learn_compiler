# Research: sources/llvm-project/lld/test/ELF/undef-suggest-version.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `undef-suggest-version.s`. Source comments identify the scenario: # For an unversioned undefined symbol, check we can suggest the symbol with the # default version. DEFAULT1: error: undefined symbol: bat. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--version-script`, `--check-prefix=DEFAULT1`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.symver`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--version-script`, `--check-prefix=DEFAULT1`, `--check-prefix=DEFAULT2`, `--check-prefix=HIDDEN1`, `--check-prefix=HIDDEN2`.
- symbols, labels, or IR functions under test: `foo.v1`, `_Z3fooi.v1`, `bar`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo 'v1 {bar;};' > %t.ver; ld.lld -shared --version-script %t.ver %t.o -o %t.so; echo 'call bat' | llvm-mc -filetype=obj -triple=x86_64 - -o %tdef1.o; ... (11 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `foo.v1`, `_Z3fooi.v1`, `bar`.
- FileCheck expectation groups include `DEFAULT1`, `DEFAULT1-NEXT`, `DEFAULT2`, `DEFAULT2-NEXT`, `HIDDEN1`, `HIDDEN1-NEXT`, `HIDDEN1-EMPTY`, `HIDDEN2`, `HIDDEN2-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 11; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
