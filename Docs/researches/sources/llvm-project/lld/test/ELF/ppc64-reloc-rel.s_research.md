# Research: sources/llvm-project/lld/test/ELF/ppc64-reloc-rel.s

## Purpose
This lit assembly test verifies ELF relocation handling for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 6 `RUN` lines and 11 FileCheck-style expectations.
- Sections: `.R_PPC64_REL14`, `.R_PPC64_REL16`, `.R_PPC64_REL24`, `.REL32_AND_REL64`.
- Symbols/labels: `rel16`, `rel64`.
- Relocations/modifiers: `R_PPC64_REL14`, `R_PPC64_REL16`, `R_PPC64_REL16_HA`, `R_PPC64_REL16_HI`, `R_PPC64_REL16_LO`, `R_PPC64_REL24`, `R_PPC64_REL32`, `R_PPC64_REL64`; `@h`, `@ha`, `@l`, `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le %s -o %t.o; ld.lld %t.o --defsym=foo=rel16+0x8000 -o %t; llvm-objdump -d --no-show-raw-insn %t | FileCheck %s`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 6.
- FileCheck-style expectation count: 11.
- declared check prefixes: `HEX`, `REL`, `SEC`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: Disassembly of section .R_PPC64_REL14:`.
