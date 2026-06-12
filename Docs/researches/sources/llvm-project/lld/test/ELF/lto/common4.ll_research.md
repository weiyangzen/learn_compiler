# Research: sources/llvm-project/lld/test/ELF/lto/common4.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-as`, `FileCheck`, `not`.
- Target triples/features: `x86_64-unknown-linux`.
- Notable linkage/visibility attributes: `dso_local`, `local_unnamed_addr`, `global`, `internal`.

## Control flow
- The lit flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux /dev/null -o %t.so.o; ld.lld -shared -o %t.so %t.so.o; llvm-as %s -o %t.o`. The file contains 7 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `llvm-as`, `ld.lld`, `FileCheck`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 7 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK-DAG`.
- Diagnostic signal includes expected failure, error, or warning output.
