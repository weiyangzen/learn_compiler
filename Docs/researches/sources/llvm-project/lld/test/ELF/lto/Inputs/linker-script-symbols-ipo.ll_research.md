# Research: sources/llvm-project/lld/test/ELF/lto/Inputs/linker-script-symbols-ipo.ll

## Purpose
Provides an LLVM IR bitcode fixture for sibling LTO linker tests; it defines or declares symbols and metadata that those tests compile with llvm-as/opt and feed to ld.lld.

## Important APIs/data structures
- This file primarily exposes lit configuration data rather than program symbols; the relevant data structures are `config.suffixes` and `config.environment`.

## Control flow
- The file has no local `RUN:` pipeline; sibling tests import it as source, assemble it to bitcode/object form, and combine it with other inputs during LTO or ELF linking.

## Dependencies
- No local external dependency is declared; the dependency direction is reversed because parent LTO tests include this file.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- There is no direct `RUN:` pipeline in this fixture; the signal comes from parent tests that assemble or link it.
