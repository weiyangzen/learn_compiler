# Research: sources/llvm-project/lld/test/ELF/lto/basic-block-sections.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `llvm-readobj`, `llvm-as`, `FileCheck`, `not`.
- Section constructs include `.text.foo {{.*}}`, `.text.foo.foo.__part.1 {{.*}}`, `.text.foo.foo.__part.2 {{.*}}`.
- Notable linkage/visibility attributes: `dso_local`, `local_unnamed_addr`.

## Control flow
- The lit flow begins with `llvm-as %s -o %t.o; ld.lld %t.o -o %t --lto-basic-block-sections=labels --lto-O0 2>&1 | FileCheck -check-prefix=LABELSWARN %s; ld.lld %t.o -o %t --lto-basic-block-sections=all --lto-O0 --save-temps`. The file contains 7 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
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
- Build/test signal is the lit `RUN:` pipeline with 7 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
