# Research: sources/llvm-project/lld/test/ELF/lto/arm-rtlibcall.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-as`, `opt`, `FileCheck`, `not`, `split-file`.
- Target triples/features: `armv7-none-unknown-eabi`.
- Relocation/data interfaces under test: `R_ARM_CALL`.
- Section constructs include `.text	00000024 __aeabi_ldivmod`, `.text	[[#]] __divmoddi4`.
- Notable linkage/visibility attributes: `global`, `dso_local`, `local_unnamed_addr`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t && cd %t; llvm-as divmoddi4.ll -o divmoddi4.bc; llvm-mc -filetype=obj -triple=armv7-none-unknown-eabi aeabi_ldivmod.s -o aeabi_ldivmod.o`. The file contains 15 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `arm`.
- Depends on LLVM test tools: `llvm-mc`, `llvm-as`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`, `opt`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 15 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
- Disassembly checks verify exact machine-code relaxation or relocation results.
