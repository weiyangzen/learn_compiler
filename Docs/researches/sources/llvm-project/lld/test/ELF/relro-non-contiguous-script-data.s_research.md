# Research: sources/llvm-project/lld/test/ELF/relro-non-contiguous-script-data.s

## Purpose
This lit assembly test verifies RELRO segment layout for x86 ELF links. It covers an expected failure or diagnostic path. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 15 `RUN` lines and 1 FileCheck-style expectations.
- Sections: `.jcr`.
- Symbols/labels: `_start`.
- Relocations/modifiers: None visible in this file.; `@progbits`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. check expected linker failures through `not`.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64 /dev/null -o %t2.o; ld.lld -shared -soname=t2 %t2.o -o %t2.so; echo "SECTIONS { \`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`, `x86_64-pc-linux`.

## Integration points
- GNU_RELRO segment and section placement logic.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.

## Test/build signals
- `RUN` command count: 15.
- FileCheck-style expectation count: 1.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
- target triples: `x86_64`, `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: error: section: .jcr is not contiguous with other relro sections`.
