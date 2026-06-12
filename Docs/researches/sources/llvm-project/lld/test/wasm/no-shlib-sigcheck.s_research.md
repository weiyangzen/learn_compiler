# Research: sources/llvm-project/lld/test/wasm/no-shlib-sigcheck.s

## Purpose
This file is a WebAssembly dynamic linking and position-independent linking regression test. Its focus is `no shlib sigcheck` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: # Fails with signature mismatch by default # Same again with shared library first.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `ret32`.
- Important wasm assembly directives include `.functype ret32 (f32) -> (i64)`, `.globl _start`, `.functype _start () -> ()`.
- FileCheck namespaces/prefixes include `ERROR`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 5 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 4 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `not`, `FileCheck`, `obj2yaml`.
- Referenced fixtures/paths: `%p/Inputs/ret32.s` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `not`, `FileCheck`, `obj2yaml`. The linker path is driven by 5 `wasm-ld` invocation(s), with notable flags `-shared`, `-o`, `-pie`, `--check-prefix=ERROR`, `--no-shlib-sigcheck`. 2 setup command(s) build wasm object or bitcode inputs before linking. 4 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Dynamic-linking and PIC behavior couples imports, GOT/table entries, relocations, and dylink metadata; a fix in one area can perturb several checks.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 9 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
