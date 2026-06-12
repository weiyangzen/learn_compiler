# Research: sources/llvm-project/lld/test/ELF/ppc64-saveres.s

## Purpose
This lit assembly test verifies PowerPC64 GPR save helper handling; PowerPC64 GPR restore helper handling; PowerPC64 save/restore helper handling for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 4 `RUN` lines and 9 FileCheck-style expectations.
- Sections: None visible in this file..
- Symbols/labels: `_start`.
- Relocations/modifiers: None visible in this file.; None visible in this file..

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=ppc64le %s -o %t.o; ld.lld -shared %t.o -o %t.so; llvm-readelf -s %t.so | FileCheck --check-prefix=NM %s`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 4.
- FileCheck-style expectation count: 9.
- declared check prefixes: `NM`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- target triples: `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: 00000000000[[#%x,RESTGPR0:]] <_restgpr0_30>:`.
