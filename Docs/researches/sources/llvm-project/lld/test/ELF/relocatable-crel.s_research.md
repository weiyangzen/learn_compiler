# Research: sources/llvm-project/lld/test/ELF/relocatable-crel.s

## Purpose
This lit assembly test verifies PLT/GOT stub generation; relocatable link output; ELF relocation handling for x86 ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 13 `RUN` lines and 46 FileCheck-style expectations.
- Sections: `.text.foo`, `.rodata.str1.1`, `.rodata`, `.text.discard`, `.data`.
- Symbols/labels: `_start`, `fb`, `foo`.
- Relocations/modifiers: `R_X86_64_32`, `R_X86_64_64`, `R_X86_64_NONE`, `R_X86_64_PC32`, `R_X86_64_PC64`, `R_X86_64_PLT32`; `@progbits`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64 -crel a.s -o a.o; llvm-mc -filetype=obj -triple=x86_64 -crel b.s -o b.o`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `split-file`, `rm`, `cd`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 13.
- FileCheck-style expectation count: 46.
- declared check prefixes: `CHECK,CRELFOO`, `CHECK,RELAFOO`, `CHECK2`, `DISCARD`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `split-file`, `rm`, `cd`.
- target triples: `x86_64`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Relocations [`.
