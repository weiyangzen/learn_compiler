# Research: sources/llvm-project/lld/test/ELF/threads.s

## Purpose
This lit regression test covers linker threading option behavior for `threads.s`. Source comments identify the scenario: # A positive integer is allowed.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `--threads=1`, `--threads=2`, `--threads=all`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--threads=1`, `--threads=2`, `--threads=all`, `-DN=all`, `--threads=0`, `-DN=0`, `--threads=-1`, `-DN=-1`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld --threads=1 %t.o -o /dev/null; ld.lld --threads=2 %t.o -o /dev/null; not ld.lld --threads=all %t.o -o /dev/null 2>&1 | FileCheck %s -DN=all; ... (6 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.

## Test/Build Signals
- RUN lines: 6; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
