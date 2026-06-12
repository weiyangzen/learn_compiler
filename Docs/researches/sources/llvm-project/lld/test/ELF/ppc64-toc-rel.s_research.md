# Research: sources/llvm-project/lld/test/ELF/ppc64-toc-rel.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 12 `RUN` lines and 3 FileCheck-style expectations.
- Sections: `.data`, `.text`.
- Symbols/labels: `global_a`, `_start`.
- Relocations/modifiers: `R_PPC64_TOC16_HA`, `R_PPC64_TOC16_LO`; `@function`, `@ha`, `@l`, `@object`, `@toc@ha`, `@toc@l`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t.o; llvm-readobj -r %t.o | FileCheck -check-prefix=RELOCS-LE %s; ld.lld %t.o -o %t`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 12.
- FileCheck-style expectation count: 3.
- declared check prefixes: `CHECK`, `HEX-BE`, `HEX-LE`, `NM`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- target triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      <_start>:`.
