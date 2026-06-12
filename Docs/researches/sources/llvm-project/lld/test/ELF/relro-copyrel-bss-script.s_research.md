# Research: sources/llvm-project/lld/test/ELF/relro-copyrel-bss-script.s

## Purpose
This lit assembly test verifies ELF relocation handling; RELRO segment layout for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 9 `RUN` lines and 2 FileCheck-style expectations.
- Sections: `.text`, `.bss`.
- Symbols/labels: `bar`, `foo`, `_start`.
- Relocations/modifiers: None visible in this file.; `@progbits`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/shared.s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/copy-in-shared.s -o %t2.o; ld.lld -shared -soname=t.so %t.o %t2.o -z separate-co`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- GNU_RELRO segment and section placement logic.
- copy relocation creation and dynamic symbol policy.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 9.
- FileCheck-style expectation count: 2.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: Type      Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flg Align`.
