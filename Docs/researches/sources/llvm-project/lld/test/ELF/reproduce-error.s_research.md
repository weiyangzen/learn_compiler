# Research: sources/llvm-project/lld/test/ELF/reproduce-error.s

## Purpose
This lit assembly test verifies linker reproducer archive capture for generic ELF links. It covers an expected failure or diagnostic path. Reproducer tarball contents are explicitly checked.

## Important APIs/data structures
- Harness directives: 5 `RUN` lines and 1 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: None visible in this file..
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. link with `ld.lld` using the encoded flags.
2. check expected linker failures through `not`.
3. compare output against FileCheck prefixes.
- First RUN sample: `rm -rf %t.dir; mkdir -p %t.dir; cd %t.dir`.

## Dependencies
- Lit requirements: None visible in this file..
- Toolchain dependencies: `ld.lld`, `FileCheck`, `tar`, `not`, `rm`, `mkdir`, `cd`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: None visible in this file..

## Integration points
- `--reproduce` archive collection and path/member ordering logic.

## Risks
- negative checks depend on diagnostic wording and failure classification.
- reproducer behavior is sensitive to path normalization and deterministic archive ordering.

## Test/build signals
- `RUN` command count: 5.
- FileCheck-style expectation count: 1.
- declared check prefixes: `RSP`.
- tools used: `ld.lld`, `FileCheck`, `tar`, `not`, `rm`, `mkdir`, `cd`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: error: cannot open abc: [[MSG]]`.
