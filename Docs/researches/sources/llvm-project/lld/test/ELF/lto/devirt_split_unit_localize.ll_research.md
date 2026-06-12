# Research: sources/llvm-project/lld/test/ELF/lto/devirt_split_unit_localize.ll

## Purpose
Checks ld.lld symbol-table behavior for local symbols, including visibility, ordering, dynamic-symbol exclusion, and undefined-local diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `opt`, `FileCheck`, `not`, `split-file`.
- Notable linkage/visibility attributes: `external`, `global`, `comdat`, `unnamed_addr`, `constant`, `dso_local`, `linkonce_odr`, `local_unnamed_addr`, `available_externally`.

## Control flow
- The lit flow begins with `split-file %s %t; opt --thinlto-bc --thinlto-split-lto-unit -o %t/Cat.o %t/Cat.ll; opt --thinlto-bc --thinlto-split-lto-unit -o %t/User.o %t/User.ll`. The file contains 7 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `ld.lld`, `FileCheck`, `split-file`, `opt`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- Integrates with ELF symbol-table construction, dynamic-symbol filtering, local/global partitioning, and relocation creation.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.
- Local symbol handling affects `.symtab` ordering, `sh_info`, dynamic symbol exclusion, and relocation binding, which can regress without changing executable behavior.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 7 directive(s).
- Diagnostic signal includes expected failure, error, or warning output.
