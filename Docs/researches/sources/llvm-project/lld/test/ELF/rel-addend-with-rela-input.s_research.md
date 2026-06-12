# Research: sources/llvm-project/lld/test/ELF/rel-addend-with-rela-input.s

## Purpose
This lit assembly test verifies ELF relocation handling for generic ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.data`.
- Symbols/labels: None visible in this file..
- Relocations/modifiers: `R_MIPS_64`, `R_MIPS_NONE`, `R_MIPS_REL32`; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=mips64-unknown-linux %s -o %t-rela.o; llvm-readobj -h -S --section-data -r %t-rela.o \; | FileCheck -check-prefix INPUT-RELA %s`.

## Dependencies
- Lit requirements: `mips`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `mips64-unknown-linux`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 0.
- lit feature requirements: `mips`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples: `mips64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
