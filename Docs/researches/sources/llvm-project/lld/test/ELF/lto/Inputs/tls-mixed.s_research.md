# Research: sources/llvm-project/lld/test/ELF/lto/Inputs/tls-mixed.s

## Purpose
Provides an assembly fixture for sibling LTO linker tests; it contributes concrete ELF symbols, sections, or relocations used by the parent LTO scenarios.

## Important APIs/data structures
- Section constructs include `.section .tbss,"awT",@nobits`.

## Control flow
- The file has no local `RUN:` pipeline; sibling tests import it as source, assemble it to bitcode/object form, and combine it with other inputs during LTO or ELF linking.

## Dependencies
- No local external dependency is declared; the dependency direction is reversed because parent LTO tests include this file.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.

## Risks
- TLS model transitions can silently change dynamic relocations, GOT/TLS descriptor layout, or call sequences, so both static and dynamic output checks matter.
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- There is no direct `RUN:` pipeline in this fixture; the signal comes from parent tests that assemble or link it.
