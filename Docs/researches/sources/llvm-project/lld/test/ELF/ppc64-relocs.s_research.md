# Research: sources/llvm-project/lld/test/ELF/ppc64-relocs.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 8 `RUN` lines and 6 FileCheck-style expectations.
- Sections: `.toc`, `.R_PPC64_TOC16_LO_DS`, `.R_PPC64_TOC16_LO`, `.R_PPC64_TOC16_HI`, `.R_PPC64_TOC`, `.text`.
- Symbols/labels: `_start`.
- Relocations/modifiers: `R_PPC64_TOC`, `R_PPC64_TOC16_HI`, `R_PPC64_TOC16_LO`, `R_PPC64_TOC16_LO_DS`; `@progbits`, `@toc@h`, `@toc@l`, `@tocbase`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t.o; ld.lld --no-toc-optimize %t.o -o %t; llvm-readelf -x .rodata -x .R_PPC64_TOC %t | FileCheck %s --check-prefix=DATALE`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 8.
- FileCheck-style expectation count: 6.
- declared check prefixes: `DATABE`, `DATALE`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- target triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: Disassembly of section .R_PPC64_TOC16_LO_DS:`.
