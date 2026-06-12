# Research: sources/llvm-project/lld/test/ELF/relocatable-versioned.s

## Purpose
This lit assembly test verifies relocatable link output for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 3 `RUN` lines and 1 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: None visible in this file..
- Relocations/modifiers: None visible in this file.; `@VERSION`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o; ld.lld -o %t2.o -r %t1.o; llvm-nm %t2.o | FileCheck %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-nm`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.

## Test/build signals
- `RUN` command count: 3.
- FileCheck-style expectation count: 1.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-nm`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: foo@VERSION`.
