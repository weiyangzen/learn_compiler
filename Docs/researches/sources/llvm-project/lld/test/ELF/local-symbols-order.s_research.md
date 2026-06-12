# Research: sources/llvm-project/lld/test/ELF/local-symbols-order.s

## Purpose
Checks ld.lld symbol-table behavior for local symbols, including visibility, ordering, dynamic-symbol exclusion, and undefined-local diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Target triples/features: `x86_64-unknown-linux`.
- Section constructs include `.data; .file "file2"; foo2:; .global bar2; .hidden bar2; bar2:' > %t2.s`, `.text`, `.data`.
- Notable linkage/visibility attributes: `global`, `hidden`.

## Control flow
- The lit flow begins with `echo '.data; .file "file2"; foo2:; .global bar2; .hidden bar2; bar2:' > %t2.s; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %t2.s -o %t2.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o`. The file contains 5 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration points
- Integrates with ELF symbol-table construction, dynamic-symbol filtering, local/global partitioning, and relocation creation.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- Local symbol handling affects `.symtab` ordering, `sh_info`, dynamic symbol exclusion, and relocation binding, which can regress without changing executable behavior.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 5 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`, `CHECK-NEXT`.
- ELF metadata checks verify sections, symbols, dynamic tables, relocations, or hex dumps.
