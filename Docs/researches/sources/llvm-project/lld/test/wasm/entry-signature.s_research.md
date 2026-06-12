# Research: sources/llvm-project/lld/test/wasm/entry-signature.s

## Purpose
This file is a entry point validation and startup symbol regression test. Its focus is `entry signature` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Verify that the entry point signature can be flexible.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`.
- Important wasm assembly directives include `.globl  _start`, `.functype _start (i64) -> (f32)`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 1 wasm linker step(s), often varying flags to compare behavior or diagnostics.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`. The linker path is driven by 1 `wasm-ld` invocation(s), with notable flags `-o`. 1 setup command(s) build wasm object or bitcode inputs before linking.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The main risk is silent drift between the encoded fixture and linker behavior when command-line flags or wasm object yaml formatting changes.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 2 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
