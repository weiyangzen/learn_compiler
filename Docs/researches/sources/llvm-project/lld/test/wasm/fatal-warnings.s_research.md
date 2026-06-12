# Research: sources/llvm-project/lld/test/wasm/fatal-warnings.s

## Purpose
This file is a WebAssembly lld driver diagnostic regression test. Its focus is `fatal warnings` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `ret32`.
- Important wasm assembly directives include `.functype ret32 (f32, i64, i32) -> (i32)`, `.globl  _start`, `.functype _start () -> ()`.
- FileCheck namespaces/prefixes include `CHECK-WARN`, `CHECK-FATAL`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 2 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 2 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `FileCheck`, `not`.
- Referenced fixtures/paths: `%p/Inputs/ret32.s` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `FileCheck`, `not`. The linker path is driven by 2 `wasm-ld` invocation(s), with notable flags `-o`, `-check-prefix=CHECK-WARN`, `--fatal-warnings`, `-check-prefix=CHECK-FATAL`. 2 setup command(s) build wasm object or bitcode inputs before linking. 2 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The main risk is silent drift between the encoded fixture and linker behavior when command-line flags or wasm object yaml formatting changes.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 4 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
