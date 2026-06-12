# Research: sources/llvm-project/lld/test/wasm/dylink-non-pie.s

## Purpose
This file is a WebAssembly dynamic linking and position-independent linking regression test. Its focus is `dylink non pie` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: non-pie executable doesn't import __memory_base

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `ret32`, `f_p`.
- Assembly sections/direct sections include `.data.f_p,"",@`.
- Important wasm assembly directives include `.functype	ret32 (f32) -> (i32)`, `.globl	_start`, `.functype	_start () -> ()`, `.section	.data.f_p,"",@`, `.int32	ret32`, `.size	f_p, 4`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, `DIS`, `DIS-EMPTY`, `DIS-NEXT`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 2 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 2 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Referenced fixtures/paths: `%p/Inputs/ret32.s` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`. The linker path is driven by 2 `wasm-ld` invocation(s), with notable flags `-m`, `-shared`, `--no-entry`, `-o`, `-Bdynamic`. 2 setup command(s) build wasm object or bitcode inputs before linking. 2 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- Dynamic-linking and PIC behavior couples imports, GOT/table entries, relocations, and dylink metadata; a fix in one area can perturb several checks.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 6 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
