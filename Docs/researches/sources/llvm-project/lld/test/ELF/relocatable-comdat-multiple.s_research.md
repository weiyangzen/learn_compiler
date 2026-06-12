# Research: sources/llvm-project/lld/test/ELF/relocatable-comdat-multiple.s

## Purpose
This lit assembly test verifies relocatable link output; COMDAT handling for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 4 `RUN` lines and 26 FileCheck-style expectations.
- Sections: `.text.a`, `.text.b`.
- Symbols/labels: None visible in this file..
- Relocations/modifiers: None visible in this file.; `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %S/Inputs/relocatable-comdat-multiple.s -o %t2.o; ld.lld -r %t.o %t2.o -o %t`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.

## Test/build signals
- `RUN` command count: 4.
- FileCheck-style expectation count: 26.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Groups {`.
