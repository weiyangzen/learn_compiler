# Research: sources/llvm-project/lld/test/ELF/ppc64-tls-le-relax.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation; PowerPC64 PC-relative call/addressing semantics; PowerPC64 TOC setup/relaxation for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 5 `RUN` lines and 15 FileCheck-style expectations.
- Sections: `.tbss`.
- Symbols/labels: `getConst`, `addVal`, `TGlobal`, `GetAddrT`.
- Relocations/modifiers: None visible in this file.; `@got@tprel`, `@nobits`, `@notoc`, `@pcrel`, `@tls@pcrel`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `split-file %s %t; llvm-mc -filetype=obj -triple=powerpc64le %t/initexec -o %t/initexec.o; llvm-mc -filetype=obj -triple=powerpc64le %t/defs -o %t/defs.o`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TLS model selection and relaxation paths.
- PC-relative relocation validation and call interworking.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 5.
- FileCheck-style expectation count: 15.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK-LABEL: <GetAddrT>:`.
