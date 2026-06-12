# Research: sources/llvm-project/lld/test/wasm/lto/Inputs/libcall.ll

## Purpose
This file is a supporting LLVM IR input used by WebAssembly LTO linker tests. Its focus is `libcall` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: This function, when compiled will generate a new undefined reference to memcpy, that is not present in the bitcode object

## Important APIs/Data Structures
- Symbols/functions/globals under test include `func_with_libcall`, `llvm.memcpy.p0.p0.i64`, `entry`.
- IR metadata/attributes visible in the file include `target datalayout = "e-m:e-p:32:32-p10:8:8-p20:8:8-i64:64-n32:64-S128-ni:1:10:20"`, `target triple = "wasm32-unknown-unknown"`.

## Control Flow
- This fixture contributes IR definitions (`func_with_libcall`) whose body-level calls, returns, globals, and metadata are consumed by a higher-level link test.

## Dependencies
- Tool dependencies are implicit; no per-file `RUN:` line invokes a command.
- As an `Inputs` fixture, this file is normally compiled by another LTO test rather than run standalone.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- It is integrated indirectly: companion tests consume the IR/assembly/configuration and expose any regression through their own FileCheck expectations.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- Undefined and weak-symbol behavior is easy to regress because diagnostics, stubs, and GC reachability depend on symbol resolution details.
- LTO coverage depends on plugin/codegen defaults, cache paths, thread counts, and target feature propagation, which can make failures appear far from the source fixture.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- No standalone lit run lines are present; test signal comes when another listed or nearby test compiles this fixture as an input.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
