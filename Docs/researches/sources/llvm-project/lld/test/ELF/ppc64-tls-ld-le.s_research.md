# Research: sources/llvm-project/lld/test/ELF/ppc64-tls-ld-le.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation; PowerPC64 TOC setup/relaxation; ELF relocation handling for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 10 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.tdata`, `.text`.
- Symbols/labels: `_start`, `a`.
- Relocations/modifiers: `R_PPC64_DTPMOD64`, `R_PPC64_GOT_TLSLD16_HA`, `R_PPC64_GOT_TLSLD16_LO`, `R_PPC64_TLSLD`; `@_start`, `@a`, `@dtprel`, `@dtprel@ha`, `@dtprel@l`, `@function`, `@got@tlsld`, `@ha`, `@l`, `@object`, `@progbits`, `@tlsld`.

## Control flow
1. assemble source inputs with `llvm-mc`.
2. link with `ld.lld` using the encoded flags.
3. inspect resulting objects, executables, or archives.
4. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t.o; llvm-readelf -r %t.o | FileCheck --check-prefix=InputRelocs %s; ld.lld  %t.o -o %t`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.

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
- declared check prefixes: `Dis`, `InputRelocs`, `OutputRelocs`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- target triples: `powerpc64-unknown-linux`, `powerpc64le-unknown-linux`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
