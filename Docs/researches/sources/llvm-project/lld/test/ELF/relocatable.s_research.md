# Research: sources/llvm-project/lld/test/ELF/relocatable.s

## Purpose
This lit assembly test verifies relocatable link output; ELF relocation handling; diagnostic/statistics printing for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 12 `RUN` lines and 74 FileCheck-style expectations.
- Sections: `.text`, `.bss`.
- Symbols/labels: `x`, `y`, `main`, `blah`, `goo`.
- Relocations/modifiers: `R_X86_64_32S`; `@function`, `@object`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/relocatable.s -o %t2.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/relocatabl`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 12.
- FileCheck-style expectation count: 74.
- declared check prefixes: `CHECKTEXT`, `SECTION`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:       ElfHeader {`.
