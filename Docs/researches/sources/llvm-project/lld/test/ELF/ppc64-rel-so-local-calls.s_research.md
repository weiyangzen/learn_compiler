# Research: sources/llvm-project/lld/test/ELF/ppc64-rel-so-local-calls.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.text`.
- Symbols/labels: `baz`, `foo`, `bar`.
- Relocations/modifiers: None visible in this file.; `@function`, `@ha`, `@l`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t.o; ld.lld -shared %t.o -o %t.so; llvm-readelf --dyn-relocations %t.so | FileCheck %s -allow-empty --implicit-check-not={{.}}`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 0.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- target triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
