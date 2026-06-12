# Research: sources/llvm-project/lld/test/ELF/ppc64-split-stack-adjust-size-success.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation; split-stack prologue adjustment for PowerPC64 ELF links. It covers an expected failure or diagnostic path.

## Important APIs/data structures
- Harness directives: 17 `RUN` lines and 6 FileCheck-style expectations.
- Sections: `.note.GNU-split-stack`.
- Symbols/labels: `caller`, `main`.
- Relocations/modifiers: None visible in this file.; `@function`, `@ha`, `@l`, `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. check expected linker failures through `not`.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %p/Inputs/ppc64-no-split-stack.s -o %t2.o; ld.lld %t1.o %t2.o -o %t --defsym __morestack=0x1001`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 17.
- FileCheck-style expectation count: 6.
- declared check prefixes: `SMALL`, `ZERO`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- target triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: caller`.
