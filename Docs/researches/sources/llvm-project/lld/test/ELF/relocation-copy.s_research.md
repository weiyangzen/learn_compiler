# Research: sources/llvm-project/lld/test/ELF/relocation-copy.s

## Purpose
This lit assembly test verifies copy relocation handling; ELF relocation handling; diagnostic/statistics printing for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 35 FileCheck-style expectations.
- Sections: `.text`.
- Symbols/labels: `_start`.
- Relocations/modifiers: `R_X86_64_COPY`; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/relocation-copy.s -o %t2.o; ld.lld -shared %t2.o -soname=so -o %t.so`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- copy relocation creation and dynamic symbol policy.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 35.
- declared check prefixes: `CODE`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Name: .bss`.
