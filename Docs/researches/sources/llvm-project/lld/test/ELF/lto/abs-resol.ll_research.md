# Research: sources/llvm-project/lld/test/ELF/lto/abs-resol.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-as`.
- Target triples/features: `x86_64-pc-linux`.
- Notable linkage/visibility attributes: `external`, `global`.

## Control flow
- The lit flow begins with `llvm-as %s -o %t.o; llvm-mc -triple=x86_64-pc-linux %p/Inputs/absolute.s -o %t2.o -filetype=obj; ld.lld %t.o %t2.o -o %t3.out -pie`. The file contains 5 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Referenced companion paths from directives: `%p/Inputs/absolute.s`.
- Depends on LLVM test tools: `llvm-mc`, `llvm-as`, `ld.lld`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 5 directive(s).
