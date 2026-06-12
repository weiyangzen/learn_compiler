# Research: sources/llvm-project/lld/test/ELF/protected-function-access.s

## Purpose
This lit assembly test verifies PLT/GOT stub generation; ELF relocation handling; protected visibility access for x86 ELF links. It covers an expected failure or diagnostic path. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 7 `RUN` lines and 8 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `foo`, `_start`.
- Relocations/modifiers: `R_X86_64_JUMP_SLOT`; `@function`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. check expected linker failures through `not`.
5. inspect resulting objects, executables, or archives.
6. compare output against FileCheck prefixes.
- First RUN sample: `echo '.globl foo; .protected foo; .type foo,@function; foo:' | \; llvm-mc -filetype=obj -triple=x86_64 - -o %t2.o; ld.lld %t2.o -o %t2.so -shared -soname=so`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`, `x86_64-pc-linux`.

## Integration points
- protected visibility symbol resolution.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.

## Test/build signals
- `RUN` command count: 7.
- FileCheck-style expectation count: 8.
- declared check prefixes: `ERR`.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`, `echo`.
- target triples: `x86_64`, `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: R_X86_64_JUMP_SLOT foo 0x0`.
