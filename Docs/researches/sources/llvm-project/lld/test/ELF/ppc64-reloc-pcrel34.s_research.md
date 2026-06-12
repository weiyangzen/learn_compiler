# Research: sources/llvm-project/lld/test/ELF/ppc64-reloc-pcrel34.s

## Purpose
This lit assembly test verifies PowerPC64 PC-relative call/addressing semantics; compact relocation encoding for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 12 `RUN` lines and 6 FileCheck-style expectations.
- Sections: `.text_low`, `.text_high`.
- Symbols/labels: `GlobIntPCRel`, `glob_int`, `GlobIntPCRelOffset`, `glob_int8`, `GlobIntPCRelBigOffset`, `glob_int8_big`.
- Relocations/modifiers: None visible in this file.; `@PCREL`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `echo 'SECTIONS { \; .text_low 0x10010000: { *(.text_low) } \; .text_high 0x10080000 : { *(.text_high) } \`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64`, `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- PC-relative relocation validation and call interworking.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 12.
- FileCheck-style expectation count: 6.
- declared check prefixes: `SYMBOL`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- target triples: `powerpc64`, `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: <GlobIntPCRel>:`.
