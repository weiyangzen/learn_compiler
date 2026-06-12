# Research: sources/llvm-project/lld/test/ELF/ppc64-toc-relax2.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 17 FileCheck-style expectations.
- Sections: `.toc`.
- Symbols/labels: `_start`, `AES_encrypt`, `AES_decrypt`, `BN_free`.
- Relocations/modifiers: `R_PPC64_TOC16_HA`, `R_PPC64_TOC16_LO`, `R_PPC64_TOC16_LO_DS`; `@progbits`, `@toc@ha`, `@toc@l`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le %s -o %t.o; echo 'addis 5, 2, .LC0@toc@ha; ld 5, .LC0@toc@l(5); foo: \; .section .toc,"aw",@progbits; .LC0: .tc foo[TC], foo' \`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 17.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `echo`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: <_start>:`.
