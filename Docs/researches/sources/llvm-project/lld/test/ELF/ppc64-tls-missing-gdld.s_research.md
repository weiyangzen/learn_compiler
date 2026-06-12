# Research: sources/llvm-project/lld/test/ELF/ppc64-tls-missing-gdld.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation; PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 10 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.tbss`.
- Symbols/labels: `_start`, `x`, `__tls_get_addr`, `GeneralDynamic`, `GeneralDynamic_NOTOC`, `LocalDynamic`, `LocalDynamic_NOTOC`, `InitialExec`, `CallOnly`.
- Relocations/modifiers: `R_PPC64_GOT_TLS`, `R_PPC64_REL24`, `R_PPC64_REL24_NOTOC`, `R_PPC64_TLSGD`, `R_PPC64_TLSLD`; `@got@tlsgd`, `@got@tlsld`, `@got@tprel`, `@ha`, `@l`, `@nobits`, `@notoc`, `@tls`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `split-file %s %t; llvm-mc --triple=ppc64le %t/a.s --filetype=obj -o %t/a.o; llvm-mc --triple=ppc64le %t/b.s --filetype=obj -o %t/b.o`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `split-file`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TLS model selection and relaxation paths.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 10.
- FileCheck-style expectation count: 0.
- declared check prefixes: `DIS`, `DIS2`, `HEX`, `WARN`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `split-file`.
- target triples: `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
