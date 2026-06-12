# Research: sources/llvm-project/lld/test/ELF/lto/aarch64-pac-got-func.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `llvm-readelf`, `llvm-as`, `FileCheck`.
- Relocation/data interfaces under test: `R_AARCH64_AUTH_GLOB_DAT`.
- Notable linkage/visibility attributes: `external`, `global`.

## Control flow
- The lit flow begins with `llvm-as %s -o %t.o; ld.lld %t.o -shared -o %t; llvm-readelf -r -x.got %t | FileCheck %s`.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `aarch64`.
- Depends on LLVM test tools: `llvm-as`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 3 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
