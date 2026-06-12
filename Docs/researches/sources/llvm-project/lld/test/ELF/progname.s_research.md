# Research: sources/llvm-project/lld/test/ELF/progname.s

## Purpose
This lit assembly test verifies ELF linker regression behavior for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 14 `RUN` lines and 8 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `__progname`, `bar`, `_start`.
- Relocations/modifiers: None visible in this file.; `@GOT`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; echo ".global __progname; .data; .dc.a __progname" > %t2.s; llvm-mc -filetype=obj -triple=x86_64-pc-linux %t2.s -o %t2.o`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `tar`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`, `x86_64-pc-linux`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 14.
- FileCheck-style expectation count: 8.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `tar`, `echo`.
- target triples: `x86_64`, `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Name:     __progname`.
