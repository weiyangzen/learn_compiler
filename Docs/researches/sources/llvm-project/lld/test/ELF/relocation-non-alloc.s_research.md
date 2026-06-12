# Research: sources/llvm-project/lld/test/ELF/relocation-non-alloc.s

## Purpose
This lit assembly test verifies ELF relocation handling for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 7 `RUN` lines and 21 FileCheck-style expectations.
- Sections: `foo`, `.data`.
- Symbols/labels: `zed`, `bar`.
- Relocations/modifiers: `R_X86_64_64`, `R_X86_64_RELATIVE`; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t; ld.lld %t -o %t2 -shared --apply-dynamic-relocs; llvm-readobj -S --section-data -r %t2 | FileCheck -check-prefix CHECK -check-prefix APPLYDYNREL %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 7.
- FileCheck-style expectation count: 21.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Name: foo`.
