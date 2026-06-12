# Research: sources/llvm-project/lld/test/wasm/init-fini.ll

## Purpose
This file is a WebAssembly lld regression test. Its focus is `init fini` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `func1`, `func2`, `func3`, `func4`, `_start`, `externCtor`, `externDtor`, `__wasm_call_ctors`, `__cxa_atexit`, `llvm.global_ctors`, `llvm.global_dtors`, `entry`.
- LLVM IR global definitions include `@llvm.global_ctors`, `@llvm.global_dtors`, giving the linker concrete data, relocation, visibility, or GC inputs.
- IR metadata/attributes visible in the file include `target triple = "wasm32-unknown-unknown"`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`, `RELOC`, `RELOC-NEXT`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 2 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 2 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Referenced fixtures/paths: `%S/Inputs/global-ctor-dtor.ll` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 2 `wasm-ld` invocation(s), with notable flags `--allow-undefined`, `-o`, `-r`. 2 setup command(s) build wasm object or bitcode inputs before linking. 2 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Undefined and weak-symbol behavior is easy to regress because diagnostics, stubs, and GC reachability depend on symbol resolution details.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 6 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
