# Research: sources/llvm-project/lld/test/wasm/gc-imports.s

## Purpose
This file is a WebAssembly import handling regression test. Its focus is `gc imports` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `unused_undef_function`, `used_undef_function`, `use_undef_global`, `foo`.
- Important wasm assembly directives include `.functype unused_undef_function (i64) -> (i64)`, `.functype used_undef_function () -> (i32)`, `.functype use_undef_global () -> (i64)`, `.functype foo (i64) -> (i64)`, `.globl _start`, `.functype _start () -> ()`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`, `NO-GC`, `NO-GC-NEXT`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 2 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 2 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Referenced fixtures/paths: `%S/Inputs/undefined-globals.s` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 2 `wasm-ld` invocation(s), with notable flags `--allow-undefined`, `-o`, `--no-gc-sections`. 2 setup command(s) build wasm object or bitcode inputs before linking. 2 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Undefined and weak-symbol behavior is easy to regress because diagnostics, stubs, and GC reachability depend on symbol resolution details.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 7 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
