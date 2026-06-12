# Research: sources/llvm-project/lld/test/ELF/relocation-relative-weak.s

## Purpose
This lit assembly test verifies PLT/GOT stub generation; ELF relocation handling for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 5 `RUN` lines and 3 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `_start`, `w`.
- Relocations/modifiers: `R_X86_64_JUMP_SLOT`; `@PLT`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64 /dev/null -o %t1.o; ld.lld %t1.o -shared -o %t1.so; llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 5.
- FileCheck-style expectation count: 3.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples: `x86_64`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Dynamic Relocations {`.
