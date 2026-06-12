# Research: sources/llvm-project/lld/test/ELF/unresolved-symbols.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `unresolved-symbols.s`. Source comments identify the scenario: # Check that %t2.o contains undefined symbol undef. UNDCHECK: error: undefined symbol: undef UNDCHECK: >>> referenced by {{.*}}2.o:(.text+0x1). The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-symbols.s`, `-shared`, `-check-prefix=UNDCHECK`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-symbols.s`, `-shared`, `-check-prefix=UNDCHECK`, `--unresolved-symbols=xxx`, `-check-prefix=ERR1`, `--unresolved-symbols`, `--unresolved-symbols=ignore-all`, `-readobj`, `--no-undefined`, `-check-prefix=ERRUND`, `--allow-shlib-undefined`, `--unresolved-symbols=ignore-in-object-files`, `--check-prefix=SHLIB`, `--unresolved-symbols=ignore-in-shared-libs`, `--unresolved-symbols=report-all`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/unresolved-symbols.s -o %t2.o; ld.lld -shared %t2.o -o %t.so; not ld.lld %t1.o %t2.o -o /dev/null 2>&1 | \; ... (32 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `UNDCHECK`, `ERR1`, `ERRUND`, `SHLIB`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- external fixture inputs referenced: `%p/Inputs/unresolved-symbols.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 32; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
