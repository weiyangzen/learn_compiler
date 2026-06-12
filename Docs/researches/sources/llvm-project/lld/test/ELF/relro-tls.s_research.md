# Research: sources/llvm-project/lld/test/ELF/relro-tls.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation; RELRO segment layout for x86 ELF links.

## Important APIs/data structures
- Harness directives: 3 `RUN` lines and 5 FileCheck-style expectations.
- Sections: `.foo`, `.bar`.
- Symbols/labels: None visible in this file..
- Relocations/modifiers: None visible in this file.; `@nobits`, `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld %t.o -o %t; llvm-readobj -l %t | FileCheck %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`.

## Integration points
- TLS model selection and relaxation paths.
- GNU_RELRO segment and section placement logic.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 3.
- FileCheck-style expectation count: 5.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples: `x86_64`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Type: PT_GNU_RELRO`.
