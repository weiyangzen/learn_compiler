# Research: sources/llvm-project/lld/test/ELF/relocation-i686.s

## Purpose
This lit assembly test verifies PLT/GOT stub generation; ELF relocation handling; diagnostic/statistics printing for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 25 FileCheck-style expectations.
- Sections: `.R_386_32`, `.R_386_PC32`, `.R_386_GOTPC`, `.dynamic_reloc`, `.R_386_GOT32`.
- Symbols/labels: `_start`, `R_386_32`, `R_386_PC32`, `R_386_GOT32`, `R_386_PC32_2`, `R_386_GOTPC`.
- Relocations/modifiers: `R_386_32`, `R_386_GOT32`, `R_386_GOTPC`, `R_386_PC32`, `R_386_PC32_2`; `@GOT`, `@plt`, `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=i686 %s -o %t.o; llvm-mc -filetype=obj -triple=i686 %p/Inputs/shared.s -o %t2.o; ld.lld -shared %t2.o -soname=t2.so -o %t2.so`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `i686`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 25.
- declared check prefixes: `ADDR`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- target triples: `i686`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: Disassembly of section .R_386_32:`.
