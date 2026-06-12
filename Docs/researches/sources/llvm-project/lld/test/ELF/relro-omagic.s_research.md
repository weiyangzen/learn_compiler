# Research: sources/llvm-project/lld/test/ELF/relro-omagic.s

## Purpose
This lit assembly test verifies PowerPC64 PC-relative call/addressing semantics; PLT/GOT stub generation; RELRO segment layout for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.data`, `.foo`.
- Symbols/labels: None visible in this file..
- Relocations/modifiers: None visible in this file.; `@GOTPCREL`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/shared.s -o %t2.o; ld.lld -shared %t2.o -o %t2.so -soname relro-omagic.s.tmp2.so`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- PC-relative relocation validation and call interworking.
- GNU_RELRO segment and section placement logic.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 0.
- declared check prefixes: `NOPHDRS`, `NORELRO`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
