# Research: sources/llvm-project/lld/test/ELF/relocation-copy-relro.s

## Purpose
This lit assembly test verifies copy relocation handling; ELF relocation handling; RELRO segment layout for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 7 `RUN` lines and 29 FileCheck-style expectations.
- Sections: `.text`.
- Symbols/labels: `_start`.
- Relocations/modifiers: `R_X86_64_COPY`; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/relocation-copy-relro.s -o %t2.o; ld.lld -shared %t2.o -soname=so -o %t.so`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- GNU_RELRO segment and section placement logic.
- copy relocation creation and dynamic symbol policy.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 7.
- FileCheck-style expectation count: 29.
- declared check prefixes: `CHECK2`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `FileCheck`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:        Name: .bss.rel.ro`.
