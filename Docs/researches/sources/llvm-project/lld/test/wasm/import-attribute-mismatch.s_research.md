# Research: sources/llvm-project/lld/test/wasm/import-attribute-mismatch.s

## Purpose
This file is a WebAssembly symbol export policy regression test. Its focus is `import attribute mismatch` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: --- main.s --- other.s

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `call_foo`, `foo`, `myglobal`, `mytable`, `mytag`.
- Important wasm assembly directives include `.functype foo () -> ()`, `.tabletype mytable, funcref`, `.globaltype myglobal, i32`, `.tagtype mytag i32`, `.globl _start`, `.functype _start () -> ()`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 1 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 1 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llvm-mc`, `not`, `wasm-ld`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `not`, `wasm-ld`, `FileCheck`. The linker path is driven by 1 `wasm-ld` invocation(s), with notable flags `--export`, `--allow-undefined`, `-o`. 2 setup command(s) build wasm object or bitcode inputs before linking. 1 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Undefined and weak-symbol behavior is easy to regress because diagnostics, stubs, and GC reachability depend on symbol resolution details.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 4 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
