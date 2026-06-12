# Research: sources/llvm-project/lld/test/wasm/duplicate-global-imports.s

## Purpose
This file is a WebAssembly import handling regression test. Its focus is `duplicate global imports` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Same import module/name/type as `g1`, should be de-duped. Imported as an i32 instead of i64, so should not be de-duped.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `g1`, `g2`, `g3`, `g4`.
- Important wasm assembly directives include `.global g1`, `.import_module g1, env`, `.import_name g1, g`, `.globaltype g1, i64, immutable`, `.global g2`, `.import_module g2, env`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 1 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 1 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 1 `wasm-ld` invocation(s), with notable flags `--no-check-features`, `-o`. 1 setup command(s) build wasm object or bitcode inputs before linking. 1 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 3 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
