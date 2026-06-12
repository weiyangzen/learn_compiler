# Research: sources/llvm-project/lld/test/wasm/map-file.s

## Purpose
This file is a debug information preservation and relocation regression test. Its focus is `map file` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `bar`, `write_global`, `wasm_global`, `somedata`, `somezeroes`.
- Assembly sections/direct sections include `.data.somedata,"",@`, `.bss.somezeroes,"",@`, `.debug_info,"",@`.
- Important wasm assembly directives include `.globaltype wasm_global, i32, immutable`, `.functype bar () -> (i32)`, `.functype write_global (i32) -> ()`, `.globl _start`, `.functype _start () -> ()`, `.section .data.somedata,"",@`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`, `FAIL`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 4 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 4 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `FileCheck`, `not`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `FileCheck`, `not`. The linker path is driven by 4 `wasm-ld` invocation(s), with notable flags `-o`, `-M`, `--match-full-lines`, `--strict-whitespace`, `-print-map`, `-Map=%t.map`, `-Map=/`. 1 setup command(s) build wasm object or bitcode inputs before linking. 4 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Debug-info tests can be brittle because removed functions, tombstones, and undefined references must still leave valid DWARF/name-section references.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 7 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
