# Research: sources/llvm-project/lld/test/ELF/ppc64-toc-addis-nop.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 9 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.text`.
- Symbols/labels: `bytes`, `halfs`, `words`, `doublewords`, `vec_dq`, `vec_ds`, `byteLd`, `byteSt`, `halfLd`, `halfSt`, `wordLd`, `wordSt`.
- Relocations/modifiers: `R_PPC64_TOC16_HA`, `R_PPC64_TOC16_LO`, `R_PPC64_TOC16_LO_DS`; `@function`, `@ha`, `@l`, `@toc@ha`, `@toc@l`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t.o; llvm-readelf -r %t.o | FileCheck --check-prefix=InputRelocs %s; llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %p/Inputs/shared-ppc64.s -o %t2.`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le-unknown-linux`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 9.
- FileCheck-style expectation count: 0.
- declared check prefixes: `Dis`, `InputRelocs`, `NoOpt`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- target triples: `powerpc64le-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
