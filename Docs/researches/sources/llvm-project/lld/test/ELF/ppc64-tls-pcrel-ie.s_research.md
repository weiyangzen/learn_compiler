# Research: sources/llvm-project/lld/test/ELF/ppc64-tls-pcrel-ie.s

## Purpose
This lit assembly test verifies thread-local storage relocation and relaxation; PowerPC64 PC-relative call/addressing semantics; ELF relocation handling for PowerPC64 ELF links. Shared-object mode is part of the scenario.

## Important APIs/data structures
- Harness directives: 14 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.tbss`, `.text_addr`, `.text_val`, `.text_twoval`, `.text_incrval`, `.text_incrval_half`, `.text_incrval_word`, `.text_incrval_float`, `.text_incrval_double`, `.text_incrval_dword`.
- Symbols/labels: `x`, `y`, `IEAddr`, `IEAddrCopy`, `IEVal`, `IETwoVal`, `IEIncrementVal`, `IEIncrementValHalf`, `IEIncrementValWord`, `IEIncrementValFloat`, `IEIncrementValDouble`, `IEIncrementValDword`.
- Relocations/modifiers: `R_PPC64_TPREL64`; `@got@tprel`, `@nobits`, `@pcrel`, `@tls@pcrel`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `split-file %s %t; llvm-mc -filetype=obj -triple=powerpc64le %t/asm -o %t.o; llvm-mc -filetype=obj -triple=powerpc64le %t/defs -o %t-defs.o`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `split-file`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- TLS model selection and relaxation paths.
- PC-relative relocation validation and call interworking.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 14.
- FileCheck-style expectation count: 0.
- declared check prefixes: `IE`, `IE-GOT`, `IE-RELOC`, `IE-SYM`, `LE`, `LE-GOT`, `LE-RELOC`, `LE-SYM`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `split-file`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
