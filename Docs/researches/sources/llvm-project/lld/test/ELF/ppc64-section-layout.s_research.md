# Research: sources/llvm-project/lld/test/ELF/ppc64-section-layout.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation; RELRO segment layout for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 5 `RUN` lines and 9 FileCheck-style expectations.
- Sections: `.toc`, `.tdata`, `.tbss`, `.data`.
- Symbols/labels: `_start`.
- Relocations/modifiers: None visible in this file.; `@got@ha`, `@got@l`, `@nobits`, `@progbits`, `@toc@ha`, `@toc@l`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le %s -o %t.o; llvm-mc -filetype=obj -triple=powerpc64le %p/Inputs/shared.s -o %t1.o; ld.lld -shared -soname=t1.so %t1.o -o %t1.so`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 5.
- FileCheck-style expectation count: 9.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      .text`.
