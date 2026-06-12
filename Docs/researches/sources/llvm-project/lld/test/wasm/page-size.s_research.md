# Research: sources/llvm-project/lld/test/wasm/page-size.s

## Purpose
This file is a WebAssembly import handling regression test. Its focus is `page size` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Add a symbol to smoke test that `__wasm_first_page_end` is absolute and not relative to other data.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `foo`.
- Assembly sections/direct sections include `.data.foo,"",@`.
- Important wasm assembly directives include `.globl  _start`, `.functype _start () -> (i32)`, `.section .data.foo,"",@`, `.int32  0x11111111`, `.size   foo, 4`.
- FileCheck namespaces/prefixes include `CHECK-CUSTOM`, `CHECK-CUSTOM-DIS`, `CHECK-DEFAULT`, `CHECK-DEFAULT-DIS`, `CHECK-CUSTOM-IMPORT`, `CHECK-CUSTOM-IMPORT-DIS`, `CHECK-CUSTOM-NEXT`, `CHECK-CUSTOM-DIS-NEXT`, `CHECK-DEFAULT-NEXT`, `CHECK-DEFAULT-DIS-NEXT`, `CHECK-CUSTOM-IMPORT-NEXT`, `CHECK-CUSTOM-IMPORT-DIS-NEXT`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 3 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 6 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 3 `wasm-ld` invocation(s), with notable flags `-no-gc-sections`, `-o`, `--page-size=1`, `--import-memory`. 1 setup command(s) build wasm object or bitcode inputs before linking. 6 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The main risk is silent drift between the encoded fixture and linker behavior when command-line flags or wasm object yaml formatting changes.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 10 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
