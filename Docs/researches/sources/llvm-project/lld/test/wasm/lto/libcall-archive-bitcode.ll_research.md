# Research: sources/llvm-project/lld/test/wasm/lto/libcall-archive-bitcode.ll

## Purpose
This file is a WebAssembly LTO/ThinLTO linker regression test. Its focus is `libcall archive bitcode` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: ; Ensure that no printf->puts translation occurs during LTO because puts is in ; bitcode, but was not brought into the link. This would fail the link by

## Important APIs/Data Structures
- Symbols/functions/globals under test include `puts`, `_start`, `printf`, `str`.
- LLVM IR global definitions include `@str`, giving the linker concrete data, relocation, visibility, or GC inputs.
- Important wasm assembly directives include `.globl printf`, `.functype printf (i32, i32) -> (i32)`.
- IR metadata/attributes visible in the file include `target datalayout = "e-m:e-p:32:32-p10:8:8-p20:8:8-i64:64-n32:64-S128-ni:1:10:20"`, `target triple = "wasm32-unknown-unknown"`.
- FileCheck namespaces/prefixes include `EXTRACTED`, `REQUIRES`, `CHECK-NOT`, `CHECK`, `EXTRACTED-NOT`.

## Control Flow
- The lit flow has 5 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 3 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 3 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `rm`, `cd`, `llvm-as`, `llvm-mc`, `llvm-ar`, `wasm-ld`, `obj2yaml`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `rm`, `cd`, `llvm-as`, `llvm-mc`, `llvm-ar`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 3 `wasm-ld` invocation(s), with notable flags `-o`, `--start-lib`, `--end-lib`. 3 setup command(s) build wasm object or bitcode inputs before linking. 3 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- LTO coverage depends on plugin/codegen defaults, cache paths, thread counts, and target feature propagation, which can make failures appear far from the source fixture.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 11 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
