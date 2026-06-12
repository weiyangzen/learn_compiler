# Research: sources/llvm-project/lld/test/ELF/lto/ctors.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `llvm-readobj`, `llvm-as`, `FileCheck`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `llvm-as %s -o %t.o; ld.lld %t.o -o %t.so -shared; llvm-readobj --sections %t.so | FileCheck %s`.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-as`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 3 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NOT`.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
