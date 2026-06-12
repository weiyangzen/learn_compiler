# Research: sources/llvm-project/lld/test/ELF/local-got-pie.s

## Purpose
Checks how ld.lld materializes GOT entries and relocations for local or hidden x86-64 symbols across executable, PIE, and shared-output modes.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- Target triples/features: `x86_64-unknown-linux`.
- Relocation/data interfaces under test: `R_X86_64_RELATIVE`.
- Section constructs include `.text:`.
- Notable linkage/visibility attributes: `hidden`, `global`.

## Control flow
- The lit flow begins with `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; ld.lld --hash-style=sysv %t.o -o %t -pie; llvm-readobj -S -d -r %t | FileCheck %s`. The file contains 4 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.

## Integration points
- Integrates with ELF symbol-table construction, dynamic-symbol filtering, local/global partitioning, and relocation creation.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- Local symbol handling affects `.symtab` ordering, `sh_info`, dynamic symbol exclusion, and relocation binding, which can regress without changing executable behavior.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 4 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- Disassembly checks verify exact machine-code relaxation or relocation results.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
