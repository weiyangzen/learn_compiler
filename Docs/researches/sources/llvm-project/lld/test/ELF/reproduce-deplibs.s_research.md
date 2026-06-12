# Research: sources/llvm-project/lld/test/ELF/reproduce-deplibs.s

## Purpose
This lit assembly test verifies linker reproducer archive capture for x86 ELF links. Reproducer tarball contents are explicitly checked.

## Important APIs/data structures
- Harness directives: 9 `RUN` lines and 1 FileCheck-style expectations.
- Sections: `.deplibs`.
- Symbols/labels: `foo`, `_start`.
- Relocations/modifiers: None visible in this file.; `@llvm_dependent_libraries`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. build archive inputs with `llvm-ar`.
4. link with `ld.lld` using the encoded flags.
5. inspect resulting objects, executables, or archives.
6. compare output against FileCheck prefixes.
- First RUN sample: `rm -rf %t.dir; mkdir -p %t.dir; cd %t.dir`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-ar`, `tar`, `echo`, `rm`, `mkdir`, `cd`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`.

## Integration points
- `--reproduce` archive collection and path/member ordering logic.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- reproducer behavior is sensitive to path normalization and deterministic archive ordering.

## Test/build signals
- `RUN` command count: 9.
- FileCheck-style expectation count: 1.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-ar`, `tar`, `echo`, `rm`, `mkdir`, `cd`.
- target triples: `x86_64`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: [[PATH]]/foo.a`.
