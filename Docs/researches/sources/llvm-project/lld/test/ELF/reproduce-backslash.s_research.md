# Research: sources/llvm-project/lld/test/ELF/reproduce-backslash.s

## Purpose
This lit assembly test verifies linker reproducer archive capture for x86 ELF links. Reproducer tarball contents are explicitly checked.

## Important APIs/data structures
- Harness directives: 4 `RUN` lines and 1 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: None visible in this file..
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `rm -rf %t.dir && mkdir -p %t.dir; llvm-mc %s -o %t.dir/foo\\.o -filetype=obj -triple=x86_64-pc-linux; ld.lld %t.dir/foo\\.o --reproduce %t.dir/repro.tar -o /dev/null`.

## Dependencies
- Lit requirements: `x86, system-linux`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `tar`, `rm`, `mkdir`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- `--reproduce` archive collection and path/member ordering logic.

## Risks
- reproducer behavior is sensitive to path normalization and deterministic archive ordering.

## Test/build signals
- `RUN` command count: 4.
- FileCheck-style expectation count: 1.
- lit feature requirements: `x86, system-linux`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `tar`, `rm`, `mkdir`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: repro/{{.*}}/foo\{{[\]?}}.o`.
