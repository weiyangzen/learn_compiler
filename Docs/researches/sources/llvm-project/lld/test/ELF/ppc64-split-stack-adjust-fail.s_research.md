# Research: sources/llvm-project/lld/test/ELF/ppc64-split-stack-adjust-fail.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation; split-stack prologue adjustment for PowerPC64 ELF links. It covers an expected failure or diagnostic path.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 1 FileCheck-style expectations.
- Sections: `.text`, `.note.GNU-split-stack`.
- Symbols/labels: `wrong_regs`.
- Relocations/modifiers: None visible in this file.; `@function`, `@ha`, `@l`, `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. check expected linker failures through `not`.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %p/Inputs/ppc64-no-split-stack.s -o %t2.o; not ld.lld --defsym __morestack=0x10010000 %t1.o %t2`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 1.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- target triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: error: {{.*}}.o:(.text): wrong_regs (with -fsplit-stack) calls nss_callee (without -fsplit-stack), but couldn't adjust its prologue`.
