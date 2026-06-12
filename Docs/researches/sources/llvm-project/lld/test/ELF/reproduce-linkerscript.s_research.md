# Research: sources/llvm-project/lld/test/ELF/reproduce-linkerscript.s

## Purpose
This lit assembly test verifies linker reproducer archive capture for x86 ELF links. Reproducer tarball contents are explicitly checked.

## Important APIs/data structures
- Harness directives: 9 `RUN` lines and 3 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `_start`.
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `rm -rf %t.dir; mkdir -p %t.dir/build; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.dir/build/foo.o`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `tar`, `echo`, `rm`, `mkdir`, `cd`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- `--reproduce` archive collection and path/member ordering logic.

## Risks
- reproducer behavior is sensitive to path normalization and deterministic archive ordering.

## Test/build signals
- `RUN` command count: 9.
- FileCheck-style expectation count: 3.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `tar`, `echo`, `rm`, `mkdir`, `cd`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: [[PATH]]/build/foo.script`.
