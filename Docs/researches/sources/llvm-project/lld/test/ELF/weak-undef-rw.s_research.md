# Research: sources/llvm-project/lld/test/ELF/weak-undef-rw.s

## Purpose
This lit regression test covers weak symbol resolution behavior for `weak-undef-rw.s`. Source comments identify the scenario: # gABI leaves the behavior of weak undefined references implementation defined. # We choose to resolve them statically for static linking and produce dynamic relocations # for dynamic linking (-shared or at least one input DSO).. The checked contract includes relocation or access forms such as `R_X86_64_64`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.data`, `.weak`, `.quad`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--export-dynamic`, `-readelf`, `--hex-dump=.data`, `--check-prefix=STATIC`, `-pie`, `--check-prefix=DYN`, `-z`, `-undefined-weak`, `-x`, `--check-prefix=STATIC1`, `--check-prefix=DYN1`.
- relocation/symbol access forms: `R_X86_64_64`.
- ELF sections or synthetic sections referenced: `.data`.
- symbols, labels, or IR functions under test: `_start`.
- embedded split-file inputs: `a.s`, `b.s`, `c.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o; llvm-mc -filetype=obj -triple=x86_64 b.s -o b.o; llvm-mc -filetype=obj -triple=x86_64 c.s -o c.o; ... (31 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `STATIC`, `DYN`, `STATIC-NEXT`, `STATIC-EMPTY`, `STATIC1`, `DYN1`, `STATIC1-NEXT`, `STATIC1-EMPTY`, `DYN1-NEXT`, `DYN1-EMPTY`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`, `rm`, `cd`.
- external fixture inputs referenced: `%S/Inputs/shared.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 31; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
