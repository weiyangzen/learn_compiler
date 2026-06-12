# Research: sources/llvm-project/lld/test/ELF/relocatable-gc.s

## Purpose
This lit assembly test verifies relocatable link output; diagnostic/statistics printing; COMDAT handling for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 13 `RUN` lines and 7 FileCheck-style expectations.
- Sections: `qux`, `.text.bar`, `.text.foo`, `.fred`, `.text`.
- Symbols/labels: `_start`, `bar`, `foo`, `fred`.
- Relocations/modifiers: None visible in this file.; `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld -r --gc-sections --print-gc-sections %t.o -o %t; llvm-readelf -S -s %t | FileCheck %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `tar`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.

## Test/build signals
- `RUN` command count: 13.
- FileCheck-style expectation count: 7.
- declared check prefixes: `KEEP_GROUP`, `KEEP_START`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `tar`.
- target triples: `x86_64`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      [ 1] .group`.
