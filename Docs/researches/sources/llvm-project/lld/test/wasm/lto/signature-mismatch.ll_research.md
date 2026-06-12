# Research: sources/llvm-project/lld/test/wasm/lto/signature-mismatch.ll

## Purpose
This file is a WebAssembly LTO/ThinLTO linker regression test. Its focus is `signature mismatch` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Test that functions defined in bitcode correctly report signature mismatches with existing undefined sybmols in normal objects.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `f`.
- IR metadata/attributes visible in the file include `target triple = "wasm32-unknown-unknown"`.
- FileCheck namespaces/prefixes include `CHECK`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 1 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 1 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llc`, `llvm-as`, `not`, `wasm-ld`, `FileCheck`.
- Referenced fixtures/paths: `%S/Inputs/archive.ll` (listed).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llc`, `llvm-as`, `not`, `wasm-ld`, `FileCheck`. The linker path is driven by 1 `wasm-ld` invocation(s), with notable flags `--fatal-warnings`, `-o`. 2 setup command(s) build wasm object or bitcode inputs before linking. 1 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- Undefined and weak-symbol behavior is easy to regress because diagnostics, stubs, and GC reachability depend on symbol resolution details.
- LTO coverage depends on plugin/codegen defaults, cache paths, thread counts, and target feature propagation, which can make failures appear far from the source fixture.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 3 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
