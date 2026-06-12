# Research: sources/llvm-project/lld/test/ELF/ppc64-reloc-pcrel34-overflow.s

## Purpose
This lit assembly test verifies PowerPC64 PC-relative call/addressing semantics; ELF relocation handling; compact relocation encoding for PowerPC64 ELF links. It covers an expected failure or diagnostic path.

## Important APIs/data structures
- Harness directives: 8 `RUN` lines and 2 FileCheck-style expectations.
- Sections: `.data`.
- Symbols/labels: `glob_overflow`.
- Relocations/modifiers: `R_PPC64_PCREL34`; `@PCREL`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. check expected linker failures through `not`.
5. compare output against FileCheck prefixes.
- First RUN sample: `echo 'SECTIONS { \; .text 0x10000: { *(.text) } \; .data 0x200010000 : { *(.data) } \`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64`, `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- PC-relative relocation validation and call interworking.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 8.
- FileCheck-style expectation count: 2.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
- target triples: `powerpc64`, `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: error: {{.*}}:(.text+0x0): relocation R_PPC64_PCREL34 out of range: 8589934592 is not in [-8589934592, 8589934591]; references section '.data'`.
