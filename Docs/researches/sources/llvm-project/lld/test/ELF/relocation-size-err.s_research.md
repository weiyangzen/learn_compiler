# Research: sources/llvm-project/lld/test/ELF/relocation-size-err.s

## Purpose
This lit assembly test verifies ELF relocation handling for x86 ELF links. It covers an expected failure or diagnostic path. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 2 `RUN` lines and 1 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `foo`.
- Relocations/modifiers: `R_X86_64_SIZE64`; `@SIZE`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. check expected linker failures through `not`.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; not ld.lld %t.o -o /dev/null -shared 2>&1 | FileCheck %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- negative checks depend on diagnostic wording and failure classification.

## Test/build signals
- `RUN` command count: 2.
- FileCheck-style expectation count: 1.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:  error: relocation R_X86_64_SIZE64 cannot be used against symbol 'foo'; recompile with -fPIC`.
