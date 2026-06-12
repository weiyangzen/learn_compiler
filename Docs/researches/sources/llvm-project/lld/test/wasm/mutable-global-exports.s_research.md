# Research: sources/llvm-project/lld/test/wasm/mutable-global-exports.s

## Purpose
This file is a WebAssembly symbol export policy regression test. Its focus is `mutable global exports` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Should fail without mutable globals feature enabled. Explcitly check that __stack_pointer can be exported

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `foo_global`, `bar_global`.
- Assembly sections/direct sections include `.custom_section.target_features,"",@`.
- Important wasm assembly directives include `.globl _start`, `.globl foo_global`, `.globl bar_global`, `.globaltype bar_global, i32, immutable`, `.globaltype foo_global, i32`, `.functype _start () -> ()`.
- FileCheck namespaces/prefixes include `CHECK-ERR`, `CHECK-ERR-NOT`, `CHECK`, `CHECK-NEXT`, `CHECK-SP`, `CHECK-SP-NEXT`, `CHECK-ALL`, `CHECK-ALL-NEXT`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 5 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 5 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llvm-mc`, `not`, `wasm-ld`, `FileCheck`, `obj2yaml`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `not`, `wasm-ld`, `FileCheck`, `obj2yaml`. The linker path is driven by 5 `wasm-ld` invocation(s), with notable flags `--export-all`, `-o`, `-check-prefix=CHECK-ERR`, `--export=foo_global`, `--extra-features=mutable-globals`, `--export=__stack_pointer`. 1 setup command(s) build wasm object or bitcode inputs before linking. 5 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 9 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
