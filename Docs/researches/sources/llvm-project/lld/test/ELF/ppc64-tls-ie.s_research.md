# Research: sources/llvm-project/lld/test/ELF/ppc64-tls-ie.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation; PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 16 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.tdata`.
- Symbols/labels: `c`, `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `test8`, `test9`, `test_ds`, `test_lhax`.
- Relocations/modifiers: `R_PPC64_GOT_TPREL16_HA`, `R_PPC64_GOT_TPREL16_LO_DS`, `R_PPC64_TLS`, `R_PPC64_TPREL64`; `@got@tprel`, `@ha`, `@l`, `@progbits`, `@tls`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le %s -o %t.o; llvm-readobj -r %t.o | FileCheck --check-prefix=INPUT-REL %s; ld.lld -shared %t.o -o %t.so`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64`, `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TLS model selection and relaxation paths.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 16.
- FileCheck-style expectation count: 0.
- declared check prefixes: `IE`, `IE-REL`, `INPUT-REL`, `LE`, `NOREL`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- target triples: `powerpc64`, `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
