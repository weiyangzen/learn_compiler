# Research: sources/llvm-project/lld/test/wasm/data-segment-merging.ll

## Purpose
This file is a WebAssembly data segment layout regression test. Its focus is `data segment merging` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `a`, `b`, `c`, `d`, `e`, `f`.
- LLVM IR global definitions include `@a`, `@b`, `@c`, `@d`, `@e`, `@f`, giving the linker concrete data, relocation, visibility, or GC inputs.
- FileCheck namespaces/prefixes include `MERGE`, `SEPARATE`, `PASSIVE-MERGE`, `PASSIVE-SEPARATE`, `MERGE-LABEL`, `MERGE-NEXT`, `SEPARATE-NOT`, `SEPARATE-LABEL`, `SEPARATE-NEXT`, `PASSIVE-MERGE-LABEL`, `PASSIVE-MERGE-NEXT`, `PASSIVE-SEPARATE-LABEL`.

## Control Flow
- The lit flow has 3 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 6 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 6 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llc`, `wasm-ld`, `obj2yaml`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 6 `wasm-ld` invocation(s), with notable flags `-no-gc-sections`, `--no-entry`, `-o`, `--no-merge-data-segments`, `--shared-memory`, `--max-memory=131072`, `-mwasm64`. 3 setup command(s) build wasm object or bitcode inputs before linking. 6 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Dynamic-linking and PIC behavior couples imports, GOT/table entries, relocations, and dylink metadata; a fix in one area can perturb several checks.
- Data merging and string merging checks are sensitive to alignment, padding, passive-vs-active segment mode, and memory64 differences.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 15 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
