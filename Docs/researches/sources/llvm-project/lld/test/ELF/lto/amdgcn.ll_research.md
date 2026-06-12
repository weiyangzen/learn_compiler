# Research: sources/llvm-project/lld/test/ELF/lto/amdgcn.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `llvm-as`.

## Control flow
- The lit flow begins with `llvm-as %s -o %t.o; ld.lld %t.o -o %t`.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `amdgpu`.
- Depends on LLVM test tools: `llvm-as`, `ld.lld`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 2 directive(s).
