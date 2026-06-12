# Research: sources/llvm-project/lld/test/ELF/lto-plugin-ignore.s

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `opt`, `FileCheck`, `not`.
- Target triples/features: `x86_64`.

## Control flow
- The lit flow begins with `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld %t.o -o /dev/null \; -plugin path/to/liblto_plugin.so \`. The file contains 14 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `FileCheck`, `opt`.

## Integration points
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 14 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`.
- Diagnostic signal includes expected failure, error, or warning output.
