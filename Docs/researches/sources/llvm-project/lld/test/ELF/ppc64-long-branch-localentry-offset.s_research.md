# Research: sources/llvm-project/lld/test/ELF/ppc64-long-branch-localentry-offset.s

## Purpose
This lit assembly test verifies PowerPC64 long-branch thunk generation; PowerPC64 TOC setup/relaxation for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 3 `RUN` lines and 3 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `_start`, `callee`.
- Relocations/modifiers: `R_PPC64_REL24`; `@ha`, `@l`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=ppc64le %s -o %t.o; ld.lld %t.o -z separate-code -o %t; llvm-nm %t | FileCheck %s`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-nm`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- range-extension thunk and branch lookup table generation.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 3.
- FileCheck-style expectation count: 3.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-nm`.
- target triples: `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-DAG: 0000000010010000 t __long_branch_callee`.
