# Research: sources/llvm-project/lld/test/ELF/ppc64-tls-vaddr-align.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 4 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.tdata`, `.tbss`.
- Symbols/labels: `a`.
- Relocations/modifiers: None visible in this file.; `@tprel`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le %s -o %t.o; ld.lld %t.o -o %t; llvm-readelf -S -l %t | FileCheck --check-prefix=SEC %s`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TLS model selection and relaxation paths.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 4.
- FileCheck-style expectation count: 0.
- declared check prefixes: `DIS`, `SEC`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
