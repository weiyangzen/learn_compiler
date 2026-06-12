# Research: sources/llvm-project/lld/test/ELF/relative-dynamic-reloc.s

## Purpose
This lit assembly test verifies PLT/GOT stub generation; ELF relocation handling; undefined/weak symbol handling for x86 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 3 `RUN` lines and 39 FileCheck-style expectations.
- Sections: `abc`, `.data`.
- Symbols/labels: `bar`, `foo`, `localfunc`.
- Relocations/modifiers: `R_X86_64_64`, `R_X86_64_RELATIVE`; `@PLT`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; ld.lld -shared %t.o -o %t.so; llvm-readobj --symbols -r --dyn-syms %t.so | FileCheck %s`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-unknown-linux`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.

## Test/build signals
- `RUN` command count: 3.
- FileCheck-style expectation count: 39.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples: `x86_64-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      Relocations [`.
