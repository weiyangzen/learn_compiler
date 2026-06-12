# Research: sources/llvm-project/lld/test/wasm/export.s

## Purpose
This file is a WebAssembly symbol export policy regression test. Its focus is `export` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Test in default mode Now test in Emscripten mode

## Important APIs/Data Structures
- Symbols/functions/globals under test include `hidden_function`, `default_function`, `used_function`, `_start`.
- Important wasm assembly directives include `.hidden hidden_function`, `.globl hidden_function`, `.functype hidden_function () -> (i32)`, `.globl default_function`, `.functype default_function () -> (i32)`, `.globl used_function`.
- FileCheck namespaces/prefixes include `CHECK`, `EMSCRIPTEN`, `CHECK-ERROR`, `CHECK-NOT`, `CHECK-NEXT`, `EMSCRIPTEN-NEXT`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 4 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 4 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llvm-mc`, `not`, `wasm-ld`, `FileCheck`, `obj2yaml`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `not`, `wasm-ld`, `FileCheck`, `obj2yaml`. The linker path is driven by 4 `wasm-ld` invocation(s), with notable flags `--export=missing`, `-o`, `-check-prefix=CHECK-ERROR`, `--export=hidden_function`. 2 setup command(s) build wasm object or bitcode inputs before linking. 4 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 8 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
