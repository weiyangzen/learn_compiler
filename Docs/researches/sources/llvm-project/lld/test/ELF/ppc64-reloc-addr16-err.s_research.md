# Research: sources/llvm-project/lld/test/ELF/ppc64-reloc-addr16-err.s

## Purpose
This lit assembly test verifies ELF linker regression behavior for PowerPC64 ELF links. It covers an expected failure or diagnostic path.

## Important APIs/data structures
- Harness directives: 10 `RUN` lines and 0 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: None visible in this file..
- Relocations/modifiers: `R_PPC64_ADDR16_HA`, `R_PPC64_ADDR16_HI`, `R_PPC64_ADDR16_HIGH`; `@h`, `@ha`, `@high`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. check expected linker failures through `not`.
- First RUN sample: `llvm-mc -filetype=obj -triple=ppc64le --defsym HI=1 %s -o %thi.o; ld.lld %thi.o --defsym=a=0x7fffffff -o /dev/null; not ld.lld %thi.o --defsym=a=0x80000000 -o /dev/null`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 10.
- FileCheck-style expectation count: 0.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `not`.
- target triples: `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
