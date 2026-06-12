# Research: sources/llvm-project/lld/test/ELF/ppc64-undefined.s

## Purpose
This lit assembly test verifies undefined/weak symbol handling for PowerPC64 ELF links. It covers an expected failure or diagnostic path.

## Important APIs/data structures
- Harness directives: 2 `RUN` lines and 0 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `_start`.
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. check expected linker failures through `not`.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le %s -o %t.o; not ld.lld %t.o -o /dev/null 2>&1 | FileCheck %s --check-prefix=ERR`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- undefined and weak symbol reporting.

## Risks
- negative checks depend on diagnostic wording and failure classification.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 2.
- FileCheck-style expectation count: 0.
- declared check prefixes: `ERR`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
