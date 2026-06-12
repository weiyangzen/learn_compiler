# Research: sources/llvm-project/lld/test/wasm/lto/stub-library.s

## Purpose
This file is a WebAssembly LTO/ThinLTO linker regression test. Its focus is `stub library` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: # The function `bar` is declared in stub.so and depends on `foo` which is # defined in an LTO object.  We also test the case where the LTO object is

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `bar`.
- Important wasm assembly directives include `.functype bar () -> ()`, `.globl _start`, `.functype _start () -> ()`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`, `CHECK-NOT`.

## Control Flow
- The lit flow has 5 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 2 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 2 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-mc`, `mkdir`, `llvm-as`, `wasm-ld`, `obj2yaml`, `FileCheck`, `rm`, `llvm-ar`.
- Referenced fixtures/paths: `%S/Inputs/funcs.ll` (listed), `%p/Inputs/stub.so` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `mkdir`, `llvm-as`, `wasm-ld`, `obj2yaml`, `FileCheck`, `rm`, `llvm-ar`. The linker path is driven by 2 `wasm-ld` invocation(s), with notable flags `-o`. 2 setup command(s) build wasm object or bitcode inputs before linking. 2 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Undefined and weak-symbol behavior is easy to regress because diagnostics, stubs, and GC reachability depend on symbol resolution details.
- LTO coverage depends on plugin/codegen defaults, cache paths, thread counts, and target feature propagation, which can make failures appear far from the source fixture.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 9 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
