# Research: sources/llvm-project/lld/test/wasm/debug-removed-fn.ll

## Purpose
This file is a debug information preservation and relocation regression test. Its focus is `debug removed fn` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: ModuleID = 't.bc' Function Attrs: noinline nounwind optnone

## Important APIs/Data Structures
- Symbols/functions/globals under test include `foo`, `bar`, `entry`.
- IR metadata/attributes visible in the file include `target datalayout = "e-m:e-p:32:32-i64:64-n32:64-S128"`, `target triple = "wasm32-unknown-unknown-wasm"`, `attributes #0 = { noinline nounwind optnone "correctly-rounded-divide-sqrt-fp-math"="false" "disable-tail-calls"="false" "less-precise-fpmad"="false" "frame-pointer"="none" "no-infs-fp-math"="false" "no-jump-tables"="false" "no-nans-fp-math"="false" "no-signed-zeros-fp-math"="false" "no-trapping-math"="false" "stack-protector-buffer-size"="8" "target-cpu"="generic" "use-soft-float"="false" }`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 1 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 1 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llc`, `wasm-ld`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llc`, `wasm-ld`, `FileCheck`. The linker path is driven by 1 `wasm-ld` invocation(s), with notable flags `--no-entry`, `--export=foo`, `-o`. 1 setup command(s) build wasm object or bitcode inputs before linking. 1 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Debug-info tests can be brittle because removed functions, tombstones, and undefined references must still leave valid DWARF/name-section references.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 3 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
