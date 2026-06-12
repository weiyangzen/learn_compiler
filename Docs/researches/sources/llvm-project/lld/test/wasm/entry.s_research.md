# Research: sources/llvm-project/lld/test/wasm/entry.s

## Purpose
This file is a entry point validation and startup symbol regression test. Its focus is `entry` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: The __wasm_call_ctors is somewhat special since its created by the linker. Make sure we can use it as the entry point if we choose

## Important APIs/Data Structures
- Symbols/functions/globals under test include `entry`.
- Important wasm assembly directives include `.globl  entry`, `.functype entry () -> ()`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`, `CHECK-CTOR`, `CHECK-CTOR-NEXT`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 3 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 3 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 3 `wasm-ld` invocation(s), with notable flags `-e`, `-o`, `--entry=entry`, `--entry=__wasm_call_ctors`. 1 setup command(s) build wasm object or bitcode inputs before linking. 3 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 7 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
