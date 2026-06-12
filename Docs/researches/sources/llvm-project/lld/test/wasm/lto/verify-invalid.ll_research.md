# Research: sources/llvm-project/lld/test/wasm/lto/verify-invalid.ll

## Purpose
This file is a WebAssembly LTO/ThinLTO linker regression test. Its focus is `verify invalid` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: -disable-verify should disable the verification of bitcode.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`.
- IR metadata/attributes visible in the file include `target datalayout = "e-m:e-p:32:32-p10:8:8-p20:8:8-i64:64-n32:64-S128-ni:1:10:20"`, `target triple = "wasm32-unknown-unknown"`.
- FileCheck namespaces/prefixes include `DEFAULT-NPM`, `DEFAULT-NPM-NOT`, `DISABLE-NPM-NOT`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 2 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 2 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-as`, `wasm-ld`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-as`, `wasm-ld`, `FileCheck`. The linker path is driven by 2 `wasm-ld` invocation(s), with notable flags `-o`, `--lto-debug-pass-manager`. 1 setup command(s) build wasm object or bitcode inputs before linking. 2 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- LTO coverage depends on plugin/codegen defaults, cache paths, thread counts, and target feature propagation, which can make failures appear far from the source fixture.
- Debug-info tests can be brittle because removed functions, tombstones, and undefined references must still leave valid DWARF/name-section references.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 5 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
