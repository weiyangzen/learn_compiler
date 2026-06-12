# Research: sources/llvm-project/lld/test/ELF/ppc64-plt-stub-compatible.s

## Purpose
This lit assembly test verifies PowerPC64 PC-relative call/addressing semantics; PowerPC64 TOC setup/relaxation; PLT/GOT stub generation for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 19 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.text_start`.
- Symbols/labels: `callee`, `Global`, `p9codegen`, `p10codegen`.
- Relocations/modifiers: None visible in this file.; `@PCREL`, `@ha`, `@l`, `@notoc`, `@toc@ha`, `@toc@l`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `echo 'SECTIONS { \; .text_start 0x10010300 : { *(.text_start) } \; }' > %t.script`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `tar`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64`, `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- PC-relative relocation validation and call interworking.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 19.
- FileCheck-style expectation count: 0.
- declared check prefixes: `T2`, `T3`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `tar`, `echo`.
- target triples: `powerpc64`, `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
