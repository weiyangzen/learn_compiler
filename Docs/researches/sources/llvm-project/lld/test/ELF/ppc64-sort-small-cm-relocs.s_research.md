# Research: sources/llvm-project/lld/test/ELF/ppc64-sort-small-cm-relocs.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 23 `RUN` lines and 7 FileCheck-style expectations.
- Sections: `.toc`, `.text`, `.data`.
- Symbols/labels: `_start`, `a`, `c`, `d`.
- Relocations/modifiers: None visible in this file.; `@function`, `@object`, `@progbits`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %p/Inputs/ppc64-sort-small-cm-relocs-input2.s -o %t2.o; llvm-mc -filetype=obj -triple=powerpc64`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le-unknown-linux`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 23.
- FileCheck-style expectation count: 7.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `echo`.
- target triples: `powerpc64le-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      .got`.
