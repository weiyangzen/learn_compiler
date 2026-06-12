# Research: sources/llvm-project/lld/test/ELF/ppc64-pcrel-call-to-pcrel.s

## Purpose
This lit assembly test verifies PowerPC64 PC-relative call/addressing semantics; PowerPC64 TOC setup/relaxation; compact relocation encoding for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 24 `RUN` lines and 26 FileCheck-style expectations.
- Sections: `.text_default_stother0`, `.text_default_stother1`, `.text_hidden_stother0`, `.text_hidden_stother1`.
- Symbols/labels: `callee1_stother0_default`, `callee2_stother1_default`, `caller1`, `func_local`, `caller2`, `caller3`, `caller4`.
- Relocations/modifiers: `R_PPC64_REL24_NOTOC`; `@notoc`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `echo 'SECTIONS { \; .text_default_stother0 0x10010000: { *(.text_default_stother0) } \; .text_default_stother1 0x10020000: { *(.text_default_stother1) } \`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64`, `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- PC-relative relocation validation and call interworking.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 24.
- FileCheck-style expectation count: 26.
- declared check prefixes: `CHECK`, `CHECK-HIDDEN`, `SYMBOL`, `SYMBOL-GLOBAL`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- target triples: `powerpc64`, `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: <callee1_stother0_default>:`.
