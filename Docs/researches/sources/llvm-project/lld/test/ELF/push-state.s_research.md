# Research: sources/llvm-project/lld/test/ELF/push-state.s

## Purpose
This lit assembly test verifies archive handling for x86 ELF links. It covers an expected failure or diagnostic path. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 20 `RUN` lines and 0 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `_start`.
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. build archive inputs with `llvm-ar`.
3. link with `ld.lld` using the encoded flags.
4. check expected linker failures through `not`.
5. inspect resulting objects, executables, or archives.
6. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux \; %p/Inputs/whole-archive.s -o %t2.o`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-ar`, `not`, `rm`, `mkdir`, `cp`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- negative checks depend on diagnostic wording and failure classification.

## Test/build signals
- `RUN` command count: 20.
- FileCheck-style expectation count: 0.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-ar`, `not`, `rm`, `mkdir`, `cp`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
