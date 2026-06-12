# Research: sources/llvm-project/lld/test/ELF/ppc64-local-exec-tls.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation; PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links. It covers an expected failure or diagnostic path. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 5 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.tdata`, `.text`.
- Symbols/labels: `test_local_exec`, `a`, `b`, `test_tprel`, `test_hi`, `test_ds`, `test_lo_ds`, `test_highest_a`, `test_highest`.
- Relocations/modifiers: `R_PPC64_TPREL16`, `R_PPC64_TPREL16_DS`, `R_PPC64_TPREL16_HA`, `R_PPC64_TPREL16_HI`, `R_PPC64_TPREL16_HIGHER`, `R_PPC64_TPREL16_HIGHERA`, `R_PPC64_TPREL16_HIGHEST`, `R_PPC64_TPREL16_HIGHESTA`, `R_PPC64_TPREL16_LO`, `R_PPC64_TPREL16_LO_DS`; `@a`, `@b`, `@dtprel`, `@function`, `@ha`, `@l`, `@object`, `@progbits`, `@test_local_exec`, `@tprel`, `@tprel@h`, `@tprel@ha`, `@tprel@higher`, `@tprel@highera`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. check expected linker failures through `not`.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t.o; ld.lld  %t.o -o %t; llvm-readelf -r %t.o | FileCheck --check-prefix=InputRelocs %s`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le-unknown-linux`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TLS model selection and relaxation paths.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 5.
- FileCheck-style expectation count: 0.
- declared check prefixes: `Dis`, `ERR`, `InputRelocs`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `not`.
- target triples: `powerpc64le-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
