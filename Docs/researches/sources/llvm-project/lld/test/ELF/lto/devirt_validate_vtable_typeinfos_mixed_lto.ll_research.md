# Research: sources/llvm-project/lld/test/ELF/lto/devirt_validate_vtable_typeinfos_mixed_lto.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `opt`, `FileCheck`, `not`, `split-file`.
- Notable linkage/visibility attributes: `linkonce_odr`, `constant`, `internal`, `global`, `dso_local`, `unnamed_addr`.

## Control flow
- The lit flow begins with `rm -rf %t.dir; split-file %s %t.dir; cd %t.dir`. The file contains 13 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`, `x86`.
- Depends on LLVM test tools: `ld.lld`, `FileCheck`, `split-file`, `opt`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 13 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK-COMMON-IR-LABEL`, `CHECK-IR`, `CHECK-COMMON-REGULAR-IR-LABEL`, `CHECK-REGULAR-IR`.
- Diagnostic signal includes expected failure, error, or warning output.
