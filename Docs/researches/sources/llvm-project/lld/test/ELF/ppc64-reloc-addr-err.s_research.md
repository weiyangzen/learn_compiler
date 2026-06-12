# Research: sources/llvm-project/lld/test/ELF/ppc64-reloc-addr-err.s

## Purpose
This lit assembly test verifies ELF relocation handling for PowerPC64 ELF links. It covers an expected failure or diagnostic path.

## Important APIs/data structures
- Harness directives: 8 `RUN` lines and 1 FileCheck-style expectations.
- Sections: `.data`.
- Symbols/labels: `_start`.
- Relocations/modifiers: `R_PPC64_ADDR16`, `R_PPC64_ADDR32`; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. check expected linker failures through `not`.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le %s -o %t.o; llvm-mc -filetype=obj -triple=powerpc64le %S/Inputs/abs255.s -o %t255.o; llvm-mc -filetype=obj -triple=powerpc64le %S/Inputs/abs256.s -o %t256.o`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 8.
- FileCheck-style expectation count: 1.
- declared check prefixes: `OVERFLOW1`, `OVERFLOW2`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: 0x{{[0-9a-f]+}} ffff0080 ffffffff 00000080`.
