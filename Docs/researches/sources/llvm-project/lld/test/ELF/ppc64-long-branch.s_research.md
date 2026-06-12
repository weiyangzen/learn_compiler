# Research: sources/llvm-project/lld/test/ELF/ppc64-long-branch.s

## Purpose
This lit assembly test verifies PowerPC64 long-branch thunk generation; PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 16 `RUN` lines and 27 FileCheck-style expectations.
- Sections: `.text_low`, `.text_high`.
- Symbols/labels: `_start`, `high`.
- Relocations/modifiers: None visible in this file.; `@ha`, `@l`, `@localentry`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `echo 'SECTIONS { \; .text_low 0x2000: { *(.text_low) } \; .text_high 0x2002000 : { *(.text_high) } \`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `llvm-nm`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64`, `ppc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- range-extension thunk and branch lookup table generation.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 16.
- FileCheck-style expectation count: 27.
- declared check prefixes: `BRANCH-BE`, `BRANCH-LE`, `NM`, `SEC`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `llvm-nm`, `echo`.
- target triples: `ppc64`, `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      <_start>:`.
