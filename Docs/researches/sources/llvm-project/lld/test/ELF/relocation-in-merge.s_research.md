# Research: sources/llvm-project/lld/test/ELF/relocation-in-merge.s

## Purpose
This lit assembly test verifies ELF relocation handling for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 3 `RUN` lines and 1 FileCheck-style expectations.
- Sections: `.foo`.
- Symbols/labels: `bar`.
- Relocations/modifiers: None visible in this file.; `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc %s -o %t.o -filetype=obj -triple=x86_64-pc-linux; ld.lld %t.o -o %t -shared; llvm-objdump --section-headers %t | FileCheck %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.

## Test/build signals
- `RUN` command count: 3.
- FileCheck-style expectation count: 1.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:  .foo          00000008`.
