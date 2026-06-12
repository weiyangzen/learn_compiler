# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/test_sym.yaml

## Purpose
Provides the external WebAssembly debug-symbol file referenced by stripped wasm module tests.

## Important APIs and Data Structures
WASM custom `.debug_info`, `.debug_abbrev`, `.debug_line`, and `.debug_str` sections.

## Control Flow
The test materializes it as `test_sym.wasm` and points debug-file search paths at the containing directory.
The primary wasm module contains only an external-debug-info reference, so LLDB must discover this companion file before debug sections become available.

## Dependencies
Used by `TestWasm.py` together with `test_wasm_external_debug_sections.yaml`.

## Integration Points
Covers LLDB's ability to load debug information from an external wasm companion file.
It is paired with `test_wasm_external_debug_sections.yaml` and validates that debug sections need not be loaded at module runtime addresses to provide symbols.

## Risks
The filename and encoded debug-section payloads must remain consistent with the external-debug-info reference.

## Test and Build Signals
The signal is indirect: dependent LLDB API tests should be able to materialize the fixture and observe the expected module, section, symbol, or debug-info behavior.
