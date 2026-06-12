# Research: sources/llvm-project/lld/test/wasm/lto/stub-library-libcall.s

## Purpose
This file is a WebAssembly LTO/ThinLTO linker regression test. Its focus is `stub library libcall` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: The function `func_with_libcall` will generate an undefined reference to `memcpy` at LTO time.  `memcpy` itself also declared in stub.so and depends

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `func_with_libcall`.
- Important wasm assembly directives include `.functype func_with_libcall (i32, i32) -> ()`, `.globl _start`, `.functype _start () -> ()`.
- FileCheck namespaces/prefixes include `MISSING`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- The lit flow has 5 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 2 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 2 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llvm-mc`, `llvm-as`, `wasm-ld`, `opt`, `obj2yaml`, `FileCheck`, `not`.
- Referenced fixtures/paths: `%S/Inputs/funcs.ll` (listed), `%S/Inputs/libcall.ll` (listed), `%p/Inputs/stub.so` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `llvm-as`, `wasm-ld`, `opt`, `obj2yaml`, `FileCheck`, `not`. The linker path is driven by 2 `wasm-ld` invocation(s), with notable flags `-mllvm`, `-mattr=-bulk-memory,-bulk-memory-opt`, `-o`, `--check-prefix=MISSING`. 5 setup command(s) build wasm object or bitcode inputs before linking. 2 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Undefined and weak-symbol behavior is easy to regress because diagnostics, stubs, and GC reachability depend on symbol resolution details.
- LTO coverage depends on plugin/codegen defaults, cache paths, thread counts, and target feature propagation, which can make failures appear far from the source fixture.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 7 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
