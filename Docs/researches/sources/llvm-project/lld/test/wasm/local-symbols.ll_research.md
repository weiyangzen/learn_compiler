# Research: sources/llvm-project/lld/test/wasm/local-symbols.ll

## Purpose
This file is a WebAssembly symbol export policy regression test. Its focus is `local symbols` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Test that internal symbols can still be GC'd when with --export-dynamic.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `baz`, `_start`, `foo`, `bar`, `entry`.
- LLVM IR global definitions include `@foo`, `@bar`, giving the linker concrete data, relocation, visibility, or GC inputs.
- IR metadata/attributes visible in the file include `target triple = "wasm32-unknown-unknown"`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 1 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 1 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llc`, `wasm-ld`, `obj2yaml`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 1 `wasm-ld` invocation(s), with notable flags `--export-dynamic`, `-o`. 1 setup command(s) build wasm object or bitcode inputs before linking. 1 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 3 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
