# Research: sources/llvm-project/lld/test/wasm/lto/thinlto.ll

## Purpose
This file is a WebAssembly LTO/ThinLTO linker regression test. Its focus is `thinlto` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Basic ThinLTO tests. First force single-threaded mode

## Important APIs/Data Structures
- Symbols/functions/globals under test include `f`, `g`, `entry`.
- IR metadata/attributes visible in the file include `target triple = "wasm32-unknown-unknown"`.
- FileCheck namespaces/prefixes include `NM1`, `NM2`, `BAD-JOBS`.

## Control Flow
- The lit flow has 12 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 8 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 15 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `rm`, `mkdir`, `cd`, `opt`, `wasm-ld`, `llvm-nm`, `FileCheck`, `not`.
- Referenced fixtures/paths: `%p/Inputs/thinlto.ll` (listed).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `rm`, `mkdir`, `cd`, `opt`, `wasm-ld`, `llvm-nm`, `FileCheck`, `not`. The linker path is driven by 8 `wasm-ld` invocation(s), with notable flags `-r`, `-save-temps`, `--thinlto-jobs=1`, `-o`, `--thinlto-jobs=2`, `--threads=2`, `--threads=1`, `--thinlto-jobs=all`, `--thinlto-jobs=100`, `--thinlto-jobs=foo`, `--check-prefix=BAD-JOBS`. 2 setup command(s) build wasm object or bitcode inputs before linking. 15 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- LTO coverage depends on plugin/codegen defaults, cache paths, thread counts, and target feature propagation, which can make failures appear far from the source fixture.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 34 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
