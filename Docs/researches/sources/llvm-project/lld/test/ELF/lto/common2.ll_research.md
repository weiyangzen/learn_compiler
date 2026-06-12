# Research: sources/llvm-project/lld/test/ELF/lto/common2.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `llvm-readobj`, `llvm-as`, `FileCheck`.
- Section constructs include `.bss`.
- Notable linkage/visibility attributes: `global`, `hidden`, `internal`.

## Control flow
- The lit flow begins with `llvm-as %s -o %t1.o; ld.lld %t1.o -o %t -shared -save-temps; llvm-dis < %t.0.2.internalize.bc | FileCheck %s`. The file contains 4 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-as`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 4 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK-DAG`.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
