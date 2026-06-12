# Research: sources/llvm-project/lld/test/ELF/relocatable-empty-archive.s

## Purpose
This lit assembly test verifies relocatable link output; archive handling for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 4 `RUN` lines and 4 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: None visible in this file..
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. build archive inputs with `llvm-ar`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `rm -f %t.a; llvm-ar rc %t.a; ld.lld -m elf_x86_64 %t.a -o %t -r`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-ar`, `rm`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: None visible in this file..

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- coverage can drift if RUN lines and FileCheck prefixes stop matching the encoded scenario.

## Test/build signals
- `RUN` command count: 4.
- FileCheck-style expectation count: 4.
- lit feature requirements: `x86`.
- tools used: `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-ar`, `rm`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: Format: elf64-x86-64`.
