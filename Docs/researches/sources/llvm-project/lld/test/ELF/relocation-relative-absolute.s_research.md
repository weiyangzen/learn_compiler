# Research: sources/llvm-project/lld/test/ELF/relocation-relative-absolute.s

## Purpose
This lit assembly test verifies PLT/GOT stub generation; ELF relocation handling for x86 ELF links. It covers an expected failure or diagnostic path.

## Important APIs/data structures
- Harness directives: 4 `RUN` lines and 3 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `_start`.
- Relocations/modifiers: `R_X86_64_PLT32`; `@PLT`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. check expected linker failures through `not`.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %tinput1.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux \; %S/Inputs/relocation-relative-absolute.s -o %tinput2.o`.

## Dependencies
- Lit requirements: `x86`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `x86_64-pc-linux`.

## Integration points
- LLD ELF behavior named by this regression test and its assembled inputs.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.

## Test/build signals
- `RUN` command count: 4.
- FileCheck-style expectation count: 3.
- lit feature requirements: `x86`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- target triples: `x86_64-pc-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      error: relocation R_X86_64_PLT32 cannot refer to absolute symbol: answer`.
