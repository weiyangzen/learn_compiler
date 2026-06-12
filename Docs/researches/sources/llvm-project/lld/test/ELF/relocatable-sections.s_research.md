# Research: sources/llvm-project/lld/test/ELF/relocatable-sections.s

## Purpose
This lit assembly test verifies relocatable link output for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 3 `RUN` lines and 6 FileCheck-style expectations.
- Sections: `.xxx`, `.text._init`, `.text._fini`.
- Symbols/labels: `_start`, `foo`, `bar`.
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o; ld.lld -r %t1.o -o %t; llvm-objdump --section-headers %t | FileCheck %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.

## Test/build signals
- `RUN` command count: 3.
- FileCheck-style expectation count: 6.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      .text`.
