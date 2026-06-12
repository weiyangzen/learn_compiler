# Research: sources/llvm-project/lld/test/wasm/emit-relocs-fpic.s

## Purpose
This file is a WebAssembly dynamic linking and position-independent linking regression test. Its focus is `emit relocs fpic` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: We just want to make sure that processing this relocation doesn't cause corrupt output. We get most of the way there, by just checking

## Important APIs/Data Structures
- Symbols/functions/globals under test include `load_hidden_data`, `.L.hidden_data`.
- Assembly sections/direct sections include `.rodata.hidden_data,"",@`.
- Important wasm assembly directives include `.functype   load_hidden_data () -> (i32)`, `.section .rodata.hidden_data,"",@`, `.size .L.hidden_data, 1`.
- FileCheck namespaces/prefixes include `CHECK`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 1 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 1 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Referenced fixtures/paths: `%p/Inputs/ret32.s` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 1 `wasm-ld` invocation(s), with notable flags `-pie`, `--export-all`, `--no-check-features`, `--no-gc-sections`, `--no-entry`, `--emit-relocs`, `-o`. 2 setup command(s) build wasm object or bitcode inputs before linking. 1 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- Dynamic-linking and PIC behavior couples imports, GOT/table entries, relocations, and dylink metadata; a fix in one area can perturb several checks.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 4 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
