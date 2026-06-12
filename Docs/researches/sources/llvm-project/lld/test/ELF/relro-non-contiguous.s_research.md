# Research: sources/llvm-project/lld/test/ELF/relro-non-contiguous.s

## Purpose
This lit assembly test verifies PLT/GOT stub generation; RELRO segment layout for x86 ELF links. It covers an expected failure or diagnostic path. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 11 `RUN` lines and 1 FileCheck-style expectations.
- Sections: `.text`.
- Symbols/labels: `_start`, `bar`, `foo`.
- Relocations/modifiers: None visible in this file.; `@progbits`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. check expected linker failures through `not`.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/shared.s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/copy-in-shared.s -o %t2.o; ld.lld -shared %t.o %t2.o -o %t.so`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- GNU_RELRO segment and section placement logic.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.

## Test/build signals
- `RUN` command count: 11.
- FileCheck-style expectation count: 1.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: error: section: .bss.rel.ro is not contiguous with other relro sections`.
