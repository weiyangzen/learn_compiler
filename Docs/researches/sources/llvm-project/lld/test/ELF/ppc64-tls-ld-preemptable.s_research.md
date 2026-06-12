# Research: sources/llvm-project/lld/test/ELF/ppc64-tls-ld-preemptable.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 5 `RUN` lines and 4 FileCheck-style expectations.
- Sections: `.rodata`, `.tbss`.
- Symbols/labels: `foo`, `i`.
- Relocations/modifiers: `R_PPC64_DTPREL`, `R_PPC64_DTPREL16_HA`, `R_PPC64_DTPREL16_HIGHERA`, `R_PPC64_DTPREL16_HIGHESTA`, `R_PPC64_DTPREL16_LO`; `@dtprel`, `@dtprel@ha`, `@dtprel@highera`, `@dtprel@highesta`, `@dtprel@l`, `@nobits`, `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=ppc64le %s -o %t.o; ld.lld %t.o -shared -o %t.so; llvm-objdump -d --no-show-raw-insn %t.so | FileCheck %s`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TLS model selection and relaxation paths.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 5.
- FileCheck-style expectation count: 4.
- declared check prefixes: `NM`, `RODATA`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `llvm-nm`.
- target triples: `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK:      addis 4, 3, 0`.
