# Research: sources/llvm-project/lld/test/ELF/local.s

## Purpose
Checks ld.lld symbol-table behavior for local symbols, including visibility, ordering, dynamic-symbol exclusion, and undefined-local diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Target triples/features: `x86_64-pc-linux`.
- Section constructs include `.text`.
- Notable linkage/visibility attributes: `global`.

## Control flow
- The lit flow begins with `llvm-mc -save-temp-labels -filetype=obj -triple=x86_64-pc-linux %s -o %t; ld.lld %t -o %t1; llvm-readobj --symbols -S %t1 | FileCheck %s`.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration points
- Integrates with ELF symbol-table construction, dynamic-symbol filtering, local/global partitioning, and relocation creation.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- Local symbol handling affects `.symtab` ordering, `sh_info`, dynamic symbol exclusion, and relocation binding, which can regress without changing executable behavior.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 3 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
