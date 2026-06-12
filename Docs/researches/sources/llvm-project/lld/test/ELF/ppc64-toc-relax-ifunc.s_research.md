# Research: sources/llvm-project/lld/test/ELF/ppc64-toc-relax-ifunc.s

## Purpose
This lit assembly test verifies PowerPC64 TOC setup/relaxation; PLT/GOT stub generation for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 7 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.toc`.
- Symbols/labels: `ifunc`.
- Relocations/modifiers: `R_PPC64_ADDR64`, `R_PPC64_IRELATIVE`; `@progbits`, `@toc@ha`, `@toc@l`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `llvm-mc -filetype=obj -triple=powerpc64le %s -o %t.o; echo '.globl ifunc; .type ifunc, %gnu_indirect_function; ifunc:' | \; llvm-mc -filetype=obj -triple=powerpc64le - -o %t1.o`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 7.
- FileCheck-style expectation count: 0.
- declared check prefixes: `DIS`, `HEX`, `SEC`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `echo`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
