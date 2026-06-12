# Research: sources/llvm-project/lld/test/wasm/gc-sections.ll

## Purpose
This file is a section garbage collection regression test. Its focus is `gc sections` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `unused_function`, `used_function`, `_start`, `use_global`, `unused_data`, `used_data`, `entry`.
- LLVM IR global definitions include `@unused_data`, `@used_data`, giving the linker concrete data, relocation, visibility, or GC inputs.
- IR metadata/attributes visible in the file include `target triple = "wasm32-unknown-unknown"`.
- FileCheck namespaces/prefixes include `PRINT-GC`, `PRINT-GC-NOT`, `CHECK`, `CHECK-NEXT`, `NO-GC`, `NO-GC-NEXT`, `CHECK-ERROR`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 3 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 4 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llc`, `yaml2obj`, `wasm-ld`, `FileCheck`, `obj2yaml`, `not`.
- Referenced fixtures/paths: `%S/Inputs/globals.yaml` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llc`, `yaml2obj`, `wasm-ld`, `FileCheck`, `obj2yaml`, `not`. The linker path is driven by 3 `wasm-ld` invocation(s), with notable flags `-print-gc-sections`, `-o`, `--no-gc-sections`, `--gc-sections`, `--relocatable`, `-check-prefix=CHECK-ERROR`. 1 setup command(s) build wasm object or bitcode inputs before linking. 4 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 9 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
