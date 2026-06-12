# Research: sources/llvm-project/lld/test/ELF/ttext-segment.s

## Purpose
This lit regression test covers text and segment layout option behavior for `ttext-segment.s`. Source comments identify the scenario: # Check that we emit an error for -Ttext-segment.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-Ttext-segment=0x100000`, `-Ttext-segment`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-Ttext-segment=0x100000`, `-Ttext-segment`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 /dev/null -o %t.o; not ld.lld %t.o -Ttext-segment=0x100000 -o /dev/null 2>&1 | FileCheck %s; not ld.lld %t.o -Ttext-segment 0x100000 -o /dev/null 2>&1 | FileCheck %s`.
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
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
