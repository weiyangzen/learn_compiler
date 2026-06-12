# Research: sources/llvm-project/lld/test/ELF/lto/archive-3.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `llvm-as`, `llvm-ar`, `FileCheck`.
- Notable linkage/visibility attributes: `internal`.

## Control flow
- The lit flow begins with `llvm-as %S/Inputs/archive-3.ll -o %t1.o; llvm-as %s -o %t2.o; ld.lld %t1.o %t2.o  -o %t3 -save-temps`. The file contains 8 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Referenced companion paths from directives: `%S/Inputs/archive-3.ll`.
- Depends on LLVM test tools: `llvm-as`, `ld.lld`, `llvm-ar`, `FileCheck`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 8 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`.
