# Research: sources/llvm-project/lld/test/wasm/data-segments.ll

## Purpose
This file is a WebAssembly data segment layout regression test. Its focus is `data segments` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: ; atomics, shared memory => error ; bulk memory, unshared memory => active segments

## Important APIs/Data Structures
- Symbols/functions/globals under test include `a`, `b`, `c`, `d`, `e`, `f`, `g`.
- LLVM IR global definitions include `@a`, `@b`, `@c`, `@d`, `@e`, `@f`, `@g`, giving the linker concrete data, relocation, visibility, or GC inputs.
- FileCheck namespaces/prefixes include `ERROR`, `ACTIVE-LABEL`, `ACTIVE-NEXT`, `ACTIVE32-NEXT`, `ACTIVE64-NEXT`, `ACTIVE-PIC`, `ACTIVE-PIC-NEXT`, `PASSIVE-LABEL`, `PASSIVE-NEXT`, `PASSIVE-PIC`, `PASSIVE-PIC-NEXT`, `PASSIVE32-PIC-NEXT`.

## Control Flow
- The lit flow has 7 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 8 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 13 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llc`, `not`, `wasm-ld`, `FileCheck`, `obj2yaml`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llc`, `not`, `wasm-ld`, `FileCheck`, `obj2yaml`. The linker path is driven by 8 `wasm-ld` invocation(s), with notable flags `-no-gc-sections`, `--no-entry`, `--shared-memory`, `--max-memory=131072`, `-o`, `--check-prefix`, `-mwasm64`, `--import-memory`, `-pie`. 7 setup command(s) build wasm object or bitcode inputs before linking. 13 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Dynamic-linking and PIC behavior couples imports, GOT/table entries, relocations, and dylink metadata; a fix in one area can perturb several checks.
- Data merging and string merging checks are sensitive to alignment, padding, passive-vs-active segment mode, and memory64 differences.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 27 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid LLVM IR for the wasm target and for the specific `llc`/`opt` mode used by its driver test.
