# Research: sources/llvm-project/lld/test/wasm/multi-table.s

## Purpose
This file is a WebAssembly symbol export policy regression test. Its focus is `multi table` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `table_a`, `table_b`, `table_c`, `call_indirect_explicit_tables`.
- Important wasm assembly directives include `.globl  table_a`, `.tabletype table_a, funcref`, `.globl  table_b`, `.tabletype table_b, funcref`, `.globl  table_c`, `.tabletype table_c, externref`.
- FileCheck namespaces/prefixes include `MVP`, `RT-MVP`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- The lit flow has 4 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 2 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 3 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `not`, `llvm-mc`, `FileCheck`, `wasm-ld`, `obj2yaml`.
- Referenced fixtures/paths: `%p/Inputs/call-indirect.s` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `not`, `llvm-mc`, `FileCheck`, `wasm-ld`, `obj2yaml`. The linker path is driven by 2 `wasm-ld` invocation(s), with notable flags `--allow-undefined`, `--export-dynamic`, `--no-entry`, `-o`, `--check-prefix=RT-MVP`, `-o-`. 4 setup command(s) build wasm object or bitcode inputs before linking. 3 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Undefined and weak-symbol behavior is easy to regress because diagnostics, stubs, and GC reachability depend on symbol resolution details.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 6 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
