# Research: sources/llvm-project/lld/test/ELF/ppc64-restgpr1.s

## Purpose
This lit assembly test verifies PowerPC64 GPR restore helper handling for PowerPC64 ELF links. It covers an expected failure or diagnostic path.

## Important APIs/data structures
- Harness directives: 8 `RUN` lines and 0 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `_start`.
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. check expected linker failures through `not`.
5. inspect resulting objects, executables, or archives.
6. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=ppc64le %s -o %t14.o; ld.lld %t14.o -o %t14; llvm-objdump -d %t14 | FileCheck --check-prefix=R14 %s`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64`, `ppc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.

## Risks
- negative checks depend on diagnostic wording and failure classification.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 8.
- FileCheck-style expectation count: 0.
- declared check prefixes: `R14`, `R31`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `echo`.
- target triples: `ppc64`, `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
