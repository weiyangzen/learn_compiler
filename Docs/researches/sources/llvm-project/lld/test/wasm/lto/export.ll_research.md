# Research: sources/llvm-project/lld/test/wasm/lto/export.ll

## Purpose
This file is a WebAssembly LTO/ThinLTO linker regression test. Its focus is `export` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `hidden_function`, `_start`, `entry`.
- IR metadata/attributes visible in the file include `target datalayout = "e-m:e-p:32:32-p10:8:8-p20:8:8-i64:64-n32:64-S128-ni:1:10:20"`, `target triple = "wasm32-unknown-unknown"`.
- FileCheck namespaces/prefixes include `CHECK-ERROR`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 2 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 2 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llvm-as`, `not`, `wasm-ld`, `FileCheck`, `obj2yaml`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-as`, `not`, `wasm-ld`, `FileCheck`, `obj2yaml`. The linker path is driven by 2 `wasm-ld` invocation(s), with notable flags `--export=missing`, `-o`, `-check-prefix=CHECK-ERROR`, `--export=hidden_function`. 1 setup command(s) build wasm object or bitcode inputs before linking. 2 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- LTO coverage depends on plugin/codegen defaults, cache paths, thread counts, and target feature propagation, which can make failures appear far from the source fixture.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 4 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
