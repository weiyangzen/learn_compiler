# Research: sources/llvm-project/lld/test/ELF/ppc64-pcrel-cross-link.s

## Purpose
This lit assembly test verifies PowerPC64 PC-relative call/addressing semantics; PowerPC64 TOC setup/relaxation; compact relocation encoding for PowerPC64 ELF links.

## Important APIs/data structures
- Harness directives: 10 `RUN` lines and 0 FileCheck-style expectations.
- Sections: `.text_func`, `.text_callee`, `.text_caller_notoc`, `.text_caller_toc`.
- Symbols/labels: `callee_toc`, `callee_notoc`, `global`, `func`, `caller_notoc`, `caller_toc`.
- Relocations/modifiers: None visible in this file.; `@ha`, `@l`, `@notoc`, `@pcrel`, `@toc@ha`, `@toc@l`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. inspect resulting objects, executables, or archives.
5. compare output against FileCheck prefixes.
- First RUN sample: `split-file %s %t; llvm-mc -filetype=obj -triple=powerpc64le %t/callees.s -o %t-callees.o; llvm-mc -filetype=obj -triple=powerpc64le %t/callertoc.s -o %t-callertoc.o`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`, `not`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `powerpc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- range-extension thunk and branch lookup table generation.
- PC-relative relocation validation and call interworking.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 10.
- FileCheck-style expectation count: 0.
- declared check prefixes: `NOSWAP`, `SWAP`.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`, `not`.
- target triples: `powerpc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
