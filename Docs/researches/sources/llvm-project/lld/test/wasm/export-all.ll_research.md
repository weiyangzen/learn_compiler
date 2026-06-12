# Research: sources/llvm-project/lld/test/wasm/export-all.ll

## Purpose
This file is a WebAssembly symbol export policy regression test. Its focus is `export all` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Verify the --export-all flag exports hidden symbols

## Important APIs/Data Structures
- Symbols/functions/globals under test include `internal_func`, `bar`, `foo`, `_start`, `entry`.
- IR metadata/attributes visible in the file include `target triple = "wasm32-unknown-unknown"`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NOT`, `EXPORT`, `EXPORT-NOT`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 3 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 3 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llc`, `wasm-ld`, `obj2yaml`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 3 `wasm-ld` invocation(s), with notable flags `-o`, `--export-all`, `--no-gc-sections`. 1 setup command(s) build wasm object or bitcode inputs before linking. 3 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The main risk is silent drift between the encoded fixture and linker behavior when command-line flags or wasm object yaml formatting changes.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 7 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
