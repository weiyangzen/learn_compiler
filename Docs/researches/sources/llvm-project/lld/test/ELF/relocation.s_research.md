# Research: sources/llvm-project/lld/test/ELF/relocation.s

## Purpose
This lit assembly test verifies PowerPC64 PC-relative call/addressing semantics; PLT/GOT stub generation; ELF relocation handling for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 32 FileCheck-style expectations.
- Sections: `.R_X86_64_64`, `.R_X86_64_GOTPCREL`, `.R_X86_64_GOT32`, `.R_X86_64_GOT64`, `.text`, `.text2`, `.R_X86_64_32S`, `.R_X86_64_PC32`, `.R_X86_64_32S_2`.
- Symbols/labels: `R_X86_64_64`, `R_X86_64_GOTPCREL`, `R_X86_64_GOT32`, `R_X86_64_GOT64`, `_start`, `lulz`, `R_X86_64_32`, `R_X86_64_32S`, `R_X86_64_PC32`, `R_X86_64_32S_2`.
- Relocations/modifiers: `R_X86_64_32`, `R_X86_64_32S`, `R_X86_64_32S_2`, `R_X86_64_64`, `R_X86_64_GOT32`, `R_X86_64_GOT64`, `R_X86_64_GOTPCREL`, `R_X86_64_PC32`; `@got`, `@gotpcrel`, `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/shared.s -o %t2; ld.lld %t2 -soname fixed-length-string.so -o %t2.so -shared`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- PC-relative relocation validation and call interworking.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 32.
- declared check prefixes: `SEC`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Contents of section .R_X86_64_64:`.
