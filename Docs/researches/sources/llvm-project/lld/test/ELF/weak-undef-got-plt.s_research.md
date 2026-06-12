# Research: sources/llvm-project/lld/test/ELF/weak-undef-got-plt.s

## Purpose
This lit regression test covers weak symbol resolution behavior for `weak-undef-got-plt.s`. Source comments identify the scenario: NORELOC: no relocation. The checked contract includes relocation or access forms such as `R_X86_64_GLOB_DAT`, `R_X86_64_JUMP_SLOT`, `GLOB_DAT`, `JUMP_SLOT`.

## Important APIs/Data Structures
- assembler/source directives: `.weak`, `.globl`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-x86-relax-relocations=false`, `-shared`, `-readelf`, `--check-prefix=NORELOC`, `-z`, `-undefined-weak`, `-objdump`, `-dR`, `-pie`.
- relocation/symbol access forms: `R_X86_64_GLOB_DAT`, `R_X86_64_JUMP_SLOT`, `GLOB_DAT`, `JUMP_SLOT`.
- symbols, labels, or IR functions under test: `_start`.
- embedded split-file inputs: `a.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64 -x86-relax-relocations=false a.s -o a.o; llvm-mc -filetype=obj -triple=x86_64 %S/Inputs/shared.s -o s.o; ld.lld -shared s.o -o s.so; ... (18 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `NORELOC`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `split-file`, `rm`, `cd`.
- external fixture inputs referenced: `%S/Inputs/shared.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 18; FileCheck/expectation lines mentioning CHECK: 7.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
