# Research: sources/llvm-project/lld/test/ELF/ppc64-toc-call-to-pcrel.s

## Purpose
This lit assembly test verifies PowerPC64 PC-relative call/addressing semantics; PowerPC64 TOC setup/relaxation; compact relocation encoding for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 17 `RUN` lines and 13 FileCheck-style expectations.
- Sections: `.text_callee`, `.text_caller`.
- Symbols/labels: `callee`, `caller`, `global`, `caller_14`.
- Relocations/modifiers: None visible in this file.; `@ha`, `@l`, `@toc@ha`, `@toc@l`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `echo 'SECTIONS { \; .text_callee 0x10010000 : { *(.text_callee) } \; .text_caller 0x10020000 : { *(.text_caller) } \`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64`, `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- PC-relative relocation validation and call interworking.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 17.
- FileCheck-style expectation count: 13.
- declared check prefixes: `SYMBOL`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- target triples: `powerpc64`, `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: <callee>:`.
