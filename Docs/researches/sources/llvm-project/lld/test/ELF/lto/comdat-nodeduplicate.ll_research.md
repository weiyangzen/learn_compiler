# Research: sources/llvm-project/lld/test/ELF/lto/comdat-nodeduplicate.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `llvm-readelf`, `llvm-as`, `opt`, `FileCheck`, `not`, `split-file`.
- Section constructs include `.data %t/ab | FileCheck %s --check-prefix=DATA`, `.data contains a.bc:data. b.bc:data and c.bc:data are discarded.`, `.data %t/abc | FileCheck %s --check-prefix=DATA`.
- Notable linkage/visibility attributes: `comdat`, `constant`, `internal`, `hidden`, `weak`, `global`.

## Control flow
- The lit flow begins with `rm -rf %t && split-file %s %t; llvm-as %t/a.ll -o %t/a.bc; llvm-as %t/b.ll -o %t/b.bc`. The file contains 35 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-as`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`, `opt`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 35 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
