# Research: sources/llvm-project/lld/test/ELF/trace.s

## Purpose
This lit regression test covers link tracing and archive extraction diagnostics for `trace.s`. Source comments identify the scenario: # Check --trace alias. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-shared`, `-t`, `--trace`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-shared`, `-t`, `--trace`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.foo.o; ld.lld -shared %t.foo.o -o %t.so -t 2>&1 | FileCheck %s; ld.lld -shared %t.foo.o -o %t.so --trace 2>&1 | FileCheck %s`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Tracing paths for input file reporting, traced symbol reporting, and archive member extraction explanations.

## Risks
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
