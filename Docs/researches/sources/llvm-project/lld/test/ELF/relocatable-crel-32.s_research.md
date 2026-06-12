# Research: sources/llvm-project/lld/test/ELF/relocatable-crel-32.s

## Purpose
This lit assembly test verifies relocatable link output; ELF relocation handling; compact relocation encoding for generic ELF links. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 10 `RUN` lines and 29 FileCheck-style expectations.
- Sections: `.text.foo`, `.rodata.str1.1`.
- Symbols/labels: `_start`, `fb`, `foo`.
- Relocations/modifiers: `R_PPC_ADDR16_HA`, `R_PPC_ADDR16_LO`, `R_PPC_REL24`; `@ha`, `@l`, `@progbits`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=powerpc -crel a.s -o a.o; llvm-mc -filetype=obj -triple=powerpc -crel b.s -o b.o`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `split-file`, `rm`, `cd`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc`.

## Integration points
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 10.
- FileCheck-style expectation count: 29.
- declared check prefixes: `CHECK,CRELFOO`, `CHECK,RELAFOO`, `CHECK2`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `split-file`, `rm`, `cd`.
- target triples: `powerpc`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Relocations [`.
