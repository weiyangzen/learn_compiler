# Research: sources/llvm-project/lld/test/ELF/relocatable-tls.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation; PLT/GOT stub generation; relocatable link output for x86 ELF links. Shared-object mode is part of the scenario. Relocatable output is explicitly exercised.

## Important APIs/data structures
- Harness directives: 7 `RUN` lines and 1 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: None visible in this file..
- Relocations/modifiers: None visible in this file.; `@PLT`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux \; %S/Inputs/relocatable-tls.s -o %t2.o`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-nm`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- TLS model selection and relaxation paths.
- relocatable linker pipeline preserving sections, symbols, and relocations.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.

## Test/build signals
- `RUN` command count: 7.
- FileCheck-style expectation count: 1.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-nm`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: U __tls_get_addr`.
