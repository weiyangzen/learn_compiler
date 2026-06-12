# Research: sources/llvm-project/lld/test/wasm/merge-string-debug.s

## Purpose
This file is a WebAssembly section, string, or symbol merging regression test. Its focus is `merge string debug` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: Check that we -r/--reclocatable can handle string merging too

## Important APIs/Data Structures
- Symbols/functions/globals under test include `.Linfo_string0`, `.Linfo_string1`.
- Assembly sections/direct sections include `.debug_str,"S",@`, `.debug_other,"",@`, `.debug_str_offsets,"",@`.
- Important wasm assembly directives include `.section .debug_str,"S",@`, `.asciz "clang version 13.0.0"`, `.asciz "foobar"`, `.section .debug_other,"",@`, `.int32 .Linfo_string0`, `.section .debug_str_offsets,"",@`.
- FileCheck namespaces/prefixes include `CHECK`, `CHECK-O0`, `CHECK-O1`, `CHECK-OFFSETS`.

## Control Flow
- The lit flow has 2 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 4 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 4 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.

## Dependencies
- Tool dependencies: `llvm-mc`, `wasm-ld`, `FileCheck`.
- Referenced fixtures/paths: `%p/Inputs/merge-string-debug2.s` (referenced but not in this work item).

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `wasm-ld`, `FileCheck`. The linker path is driven by 4 `wasm-ld` invocation(s), with notable flags `-o`, `--no-entry`, `--relocatable`, `-O1`, `-O0`. 2 setup command(s) build wasm object or bitcode inputs before linking. 4 command(s) inspect the output with yaml, symbol, text, or diagnostic checks.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- Debug-info tests can be brittle because removed functions, tombstones, and undefined references must still leave valid DWARF/name-section references.
- Data merging and string merging checks are sensitive to alignment, padding, passive-vs-active segment mode, and memory64 differences.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 10 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Multiple check prefixes indicate variant coverage rather than separate source files.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
