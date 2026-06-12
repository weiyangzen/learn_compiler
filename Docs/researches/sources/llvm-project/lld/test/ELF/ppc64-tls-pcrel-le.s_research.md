# Research: sources/llvm-project/lld/test/ELF/ppc64-tls-pcrel-le.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation; PowerPC64 PC-relative call/addressing semantics; compact relocation encoding for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 8 `RUN` lines and 13 FileCheck-style expectations.
- Sections: `.tbss`.
- Symbols/labels: `LocalExecAddr`, `LocalExecVal`, `x`, `y`, `z`.
- Relocations/modifiers: None visible in this file.; `@TPREL`, `@nobits`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le %s -o %t.o; ld.lld %t.o -o %t; llvm-readelf -s %t | FileCheck %s --check-prefix=SYMBOL`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64`, `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TLS model selection and relaxation paths.
- PC-relative relocation validation and call interworking.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 8.
- FileCheck-style expectation count: 13.
- declared check prefixes: `SYMBOL`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- target triples: `powerpc64`, `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: <LocalExecAddr>:`.
