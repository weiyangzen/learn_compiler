# Research: sources/llvm-project/lld/test/ELF/unique-orphans.s

## Purpose
This lit regression test covers ELF linker regression behavior for `unique-orphans.s`. Source comments identify the scenario: # We should have 3 instances of orphan section foo. # Test with -r CHECK-COUNT-3: .foo. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `--unique`, `-readelf`, `-T`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.byte`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--unique`, `-readelf`, `-T`, `--check-prefix`.
- ELF sections or synthetic sections referenced: `.foo`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld %t.o -o %t.elf --unique; llvm-readelf -S %t.elf | FileCheck %s; echo 'SECTIONS { .foo : { *(.foo) }}' > %t.script; ... (6 RUN lines total)`.
- FileCheck expectation groups include `CHECK-COUNT-3`, `CHECK-NOT`, `SCRIPT`, `SCRIPT-NOT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 6; FileCheck/expectation lines mentioning CHECK: 2.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
