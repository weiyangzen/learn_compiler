# Research: sources/llvm-project/lld/test/ELF/ppc64-reloc-addr.s

## Purpose
This lit assembly test verifies ELF linker regression behavior for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 4 `RUN` lines and 16 FileCheck-style expectations.
- Sections: `.R_PPC64_ADDR32`, `.R_PPC64_ADDR16_LO`, `.R_PPC64_ADDR16_HI`, `.R_PPC64_ADDR16_HA`, `.R_PPC64_ADDR16_HIGH`, `.R_PPC64_ADDR16_HIGHER`, `.R_PPC64_ADDR16_HIGHERA`, `.R_PPC64_ADDR16_HIGHEST`, `.R_PPC64_ADDR16_HIGHESTA`.
- Symbols/labels: None visible in this file..
- Relocations/modifiers: `R_PPC64_ADDR16_HA`, `R_PPC64_ADDR16_HI`, `R_PPC64_ADDR16_HIGH`, `R_PPC64_ADDR16_HIGHER`, `R_PPC64_ADDR16_HIGHERA`, `R_PPC64_ADDR16_HIGHEST`, `R_PPC64_ADDR16_HIGHESTA`, `R_PPC64_ADDR16_LO`, `R_PPC64_ADDR32`; `@h`, `@ha`, `@high`, `@higher`, `@highera`, `@highest`, `@highesta`, `@l`, `@progbits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=ppc64le %s -o %t.o; ld.lld %t.o --defsym=a=0x0123456789abcdef --defsym=b=0x76543210 -o %t; llvm-objdump -d --no-show-raw-insn %t | FileCheck %s`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `cd`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 4.
- FileCheck-style expectation count: 16.
- declared check prefixes: `HEX,HEXLE`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `cd`.
- target triples: `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: <.R_PPC64_ADDR16_LO>:`.
