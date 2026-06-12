# Research: sources/llvm-project/lld/test/ELF/relocatable-bss.s

## Purpose
This lit assembly test verifies relocatable link output for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 3 `RUN` lines and 25 FileCheck-style expectations.
- Sections: `.text`, `.bss`.
- Symbols/labels: `_start`.
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o; ld.lld -r %t1.o -o %t; llvm-readobj --file-headers --sections -l --symbols -r %t | FileCheck %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 3.
- FileCheck-style expectation count: 25.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:       ElfHeader {`.
