# Research: sources/llvm-project/lld/test/ELF/ppc64-pcrel-call-to-toc-error.s

## Purpose
This lit assembly test verifies PowerPC64 PC-relative call/addressing semantics; PowerPC64 TOC setup/relaxation; compact relocation encoding for PowerPC64 ELF links. It covers an expected failure or diagnostic path.

## Important APIs/data structures
- Harness directives: 9 `RUN` lines and 2 FileCheck-style expectations.
- Sections: `.text_high`, `.text_low`.
- Symbols/labels: `callee`, `caller`, `global`.
- Relocations/modifiers: None visible in this file.; `@ha`, `@l`, `@notoc`, `@toc@ha`, `@toc@l`.

## Control flow
1. create auxiliary inputs or linker scripts under `%t`.
2. assemble source inputs with `llvm-mc`.
3. link with `ld.lld` using the encoded flags.
4. check expected linker failures through `not`.
5. compare output against FileCheck prefixes.
- First RUN sample: `split-file %s %t; llvm-mc -filetype=obj -triple=ppc64le %t/asm -o %t.o; not ld.lld --script %t/lds %t.o -o %t1 2>&1 | FileCheck %s`.

## Dependencies
- Lit requirements: `ppc`.
- Toolchain dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `split-file`, `not`, `rm`.
- Target triples/emulations or companion inputs are taken directly from the RUN lines; notable triples: `ppc64`, `ppc64le`.

## Integration points
- PowerPC64 target code in LLD ELF for relocations, thunks, stubs, TOC conventions, and ABI local-entry handling.
- PC-relative relocation validation and call interworking.
- TOC setup, restore insertion, and TOC relaxation.

## Risks
- order-sensitive checks may need updates after formatting or layout changes.
- relocation encodings, addends, and modifier semantics are architecture-contract details.
- hard-coded addresses, padding, or scripts make the test sensitive to layout policy.
- negative checks depend on diagnostic wording and failure classification.
- PowerPC64 ABI details such as TOC state, localentry offsets, and instruction forms can interact subtly.

## Test/build signals
- `RUN` command count: 9.
- FileCheck-style expectation count: 2.
- lit feature requirements: `ppc`.
- tools used: `llvm-mc`, `ld.lld`, `FileCheck`, `split-file`, `not`, `rm`.
- target triples: `ppc64`, `ppc64le`.
- primary signal is successful lit execution with expected linker output, diagnostics, disassembly, symbols, sections, relocations, or tar contents.
- Representative checked expectation: `CHECK: error: R12 setup stub offset is out of range: 8589934592 is not in [-8589934592, 8589934591]; references 'callee'`.
