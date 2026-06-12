# Research: sources/llvm-project/lld/test/wasm/no-strip-segment.s

## Purpose
This file is a WebAssembly data segment layout regression test. Its focus is `no strip segment` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: --gc-sections should remove non-retained and unused "weathers" section from live object liba_x.o Should not remove retained "greetings" sections from live objects main.o and liba_x.o

## Important APIs/Data Structures
- Symbols/functions/globals under test include `_start`, `grab_liba`.
- Assembly sections/direct sections include `greetings,"R",@`, `weathers,"R",@`, `weathers,"",@`.
- Important wasm assembly directives include `.functype grab_liba () -> ()`, `.globl  _start`, `.functype _start () -> ()`, `.section greetings,"R",@`, `.asciz  "hello"`, `.section weathers,"R",@`.
- FileCheck namespaces/prefixes include `GC`, `GC-NOT`, `CHECK`.

## Control Flow
- The lit flow has 5 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 1 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 2 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-mc`, `rm`, `llvm-ar`, `wasm-ld`, `FileCheck`, `obj2yaml`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `rm`, `llvm-ar`, `wasm-ld`, `FileCheck`, `obj2yaml`. The linker path is driven by 1 `wasm-ld` invocation(s), with notable flags `--gc-sections`, `-o`, `--print-gc-sections`, `--check-prefix=GC`. 3 setup command(s) build wasm object or bitcode inputs before linking. 2 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- The checks are order- and layout-sensitive, so harmless changes to wasm section ordering, symbol indexes, or yaml printing can require careful test updates.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 8 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
