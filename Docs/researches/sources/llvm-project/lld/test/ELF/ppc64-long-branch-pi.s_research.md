# Research: sources/llvm-project/lld/test/ELF/ppc64-long-branch-pi.s

## Purpose
This lit assembly test verifies PowerPC64 long-branch thunk generation; PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 12 `RUN` lines and 29 FileCheck-style expectations.
- Sections: `.text_low`, `.text_high`, `.data`.
- Symbols/labels: `_start`, `high_target`.
- Relocations/modifiers: `R_PPC64_RELATIVE`; `@got@ha`, `@tocbase`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=ppc64le %s -o %t.o; echo 'SECTIONS { \; .text_low 0x2000: { *(.text_low) } \`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64le`.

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
- `RUN` command count: 12.
- FileCheck-style expectation count: 29.
- declared check prefixes: `RELOC`, `SEC-PIE`, `SEC-SHARED`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`, `echo`.
- target triples: `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      <_start>:`.
