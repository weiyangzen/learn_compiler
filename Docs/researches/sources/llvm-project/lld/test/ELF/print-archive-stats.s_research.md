# Research: sources/llvm-project/lld/test/ELF/print-archive-stats.s

## Purpose
This lit assembly test verifies diagnostic/statistics printing; archive handling for x86 ELF links. It covers an expected failure or diagnostic path. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 15 `RUN` lines and 9 FileCheck-style expectations.
- Sections: `.deplibs`.
- Symbols/labels: `weak`, `foo`, `bar`, `baz`, `_start`.
- Relocations/modifiers: None visible in this file.; `@llvm_dependent_libraries`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. build archive inputs with `llvm-ar`.
4. link with `ld.lld` using the encoded flags.
5. check expected linker failures through `not`.
6. compare output against FileCheck prefixes.
- First RUN sample: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o; echo '.globl weak; weak:' | llvm-mc -filetype=obj -triple=x86_64 - -o weak.o`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-ar`, `split-file`, `not`, `echo`, `rm`, `cd`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- negative checks depend on diagnostic wording and failure classification.

## Test/build signals
- `RUN` command count: 15.
- FileCheck-style expectation count: 9.
- declared check prefixes: `CHECK2`, `ERR`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-ar`, `split-file`, `not`, `echo`, `rm`, `cd`.
- target triples: `x86_64`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `     CHECK:members	extracted	archive`.
