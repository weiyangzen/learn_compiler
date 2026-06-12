# Research: sources/llvm-project/lld/test/ELF/ppc64-toc-relax-constants.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 9 `RUN` lines and 7 FileCheck-style expectations.
- Sections: `.toc`.
- Symbols/labels: None visible in this file..
- Relocations/modifiers: `R_PPC64_ADDR16`, `R_PPC64_TOC16_HA`, `R_PPC64_TOC16_LO_DS`; `@progbits`, `@toc@ha`, `@toc@l`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unkown-linux %p/Inputs/ppc64-toc-relax-shared.s -o %t.o; ld.lld -shared -soname=t.so %t.o -o %t.so; llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t1.o`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le-unknown-linux`, `powerpc64le-unkown-linux`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 9.
- FileCheck-style expectation count: 7.
- declared check prefixes: `NM`, `RELOCS`, `SECTIONS`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- target triples: `powerpc64le-unknown-linux`, `powerpc64le-unkown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: nop`.
