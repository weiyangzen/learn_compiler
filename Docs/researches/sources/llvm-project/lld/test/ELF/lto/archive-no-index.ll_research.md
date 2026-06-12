# Research: sources/llvm-project/lld/test/ELF/lto/archive-no-index.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-as`, `llvm-ar`, `FileCheck`, `not`.
- Target triples/features: `x86_64-pc-linux`.

## Control flow
- The lit flow begins with `llvm-as -o %t1.o %s; llvm-as -o %t2.o %S/Inputs/archive.ll; rm -f %t1.a %t2.a`. The file contains 14 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Referenced companion paths from directives: `%S/Inputs/archive.ll`.
- Depends on LLVM test tools: `llvm-mc`, `llvm-as`, `ld.lld`, `llvm-ar`, `FileCheck`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 14 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
