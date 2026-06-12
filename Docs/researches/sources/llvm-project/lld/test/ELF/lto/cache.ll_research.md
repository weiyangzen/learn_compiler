# Research: sources/llvm-project/lld/test/ELF/lto/cache.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `opt`, `FileCheck`, `not`.
- Section constructs include `.text)`.

## Control flow
- The lit flow begins with `rm -rf %t && mkdir %t && cd %t; opt -module-hash -module-summary %s -o a.bc; opt -module-hash -module-summary %p/Inputs/cache.ll -o b.bc`. The file contains 59 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Referenced companion paths from directives: `%p/Inputs/cache.ll`.
- Depends on LLVM test tools: `ld.lld`, `FileCheck`, `opt`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 59 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK-NOT`, `CHECK`.
- Diagnostic signal includes expected failure, error, or warning output.
