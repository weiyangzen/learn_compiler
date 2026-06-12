# Research: sources/llvm-project/lld/test/ELF/local-undefined-symbol.s

## Purpose
Checks ld.lld symbol-table behavior for local symbols, including visibility, ordering, dynamic-symbol exclusion, and undefined-local diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- Target triples/features: `x86_64-unknown-linux`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; not ld.lld %t.o -o /dev/null 2>&1 | FileCheck %s`.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `FileCheck`.

## Integration points
- Integrates with ELF symbol-table construction, dynamic-symbol filtering, local/global partitioning, and relocation creation.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- Local symbol handling affects `.symtab` ordering, `sh_info`, dynamic symbol exclusion, and relocation binding, which can regress without changing executable behavior.
- The negative assertions and expected diagnostics are part of the behavior; weakening them can hide invalid-input handling regressions.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 2 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`.
- Diagnostic signal includes expected failure, error, or warning output.
