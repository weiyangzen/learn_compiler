# Research: sources/llvm-project/lld/test/ELF/undefined-opt.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `undefined-opt.s`. Source comments identify the scenario: Symbols from the archive are not in if not needed NO-UNDEFINED: Symbols [ NO-UNDEFINED: ]. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-f`, `-ar`, `-readobj`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-f`, `-ar`, `-readobj`, `--symbols`, `--check-prefix=NO-UNDEFINED`, `-u`, `--check-prefix=ONE-UNDEFINED`, `--undefined=abs`, `--check-prefix=TWO-UNDEFINED`, `--undefined`, `-shared`, `--dyn-symbols`, `--check-prefix=UNK-UNDEFINED-SO`, `-soname=t`, `--check-prefix=EXPORT-SO`.
- symbols, labels, or IR functions under test: `_start`, `export`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux \; %p/Inputs/abs.s -o %tabs.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux \; ... (27 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `export`.
- FileCheck expectation groups include `NO-UNDEFINED`, `NO-UNDEFINED-NOT`, `ONE-UNDEFINED`, `ONE-UNDEFINED-NOT`, `TWO-UNDEFINED`, `UNK-UNDEFINED-SO`, `UNK-UNDEFINED-SO-NOT`, `EXPORT-SO`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-ar`, `FileCheck`, `rm`, `echo`.
- external fixture inputs referenced: `%p/Inputs/abs.s`, `%p/Inputs/shared.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 27; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
