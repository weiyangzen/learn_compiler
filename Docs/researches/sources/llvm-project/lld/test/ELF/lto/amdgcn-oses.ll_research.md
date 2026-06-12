# Research: sources/llvm-project/lld/test/ELF/lto/amdgcn-oses.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `llvm-readobj`, `llvm-as`, `FileCheck`, `split-file`.

## Control flow
- The lit flow begins with `split-file %s %t; llvm-as %t/amdhsa.ll -o %t/amdhsa.o; ld.lld %t/amdhsa.o -o %t/amdhsa.so`. The file contains 10 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `amdgpu`.
- Depends on LLVM test tools: `llvm-as`, `ld.lld`, `llvm-readobj`, `FileCheck`, `split-file`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 10 directive(s).
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
