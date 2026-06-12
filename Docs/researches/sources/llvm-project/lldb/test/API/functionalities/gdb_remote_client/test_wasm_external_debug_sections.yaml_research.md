# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/test_wasm_external_debug_sections.yaml

## Purpose
Defines a stripped wasm module that points to an external debug-symbol wasm file.

## Important APIs and Data Structures
WASM code section and an `external_debug_info` custom section whose payload names `test_sym.wasm`.

## Control Flow
The test materializes both files, configures debug-file search paths, and verifies debug sections are found but not loaded at runtime addresses.

## Dependencies
Used by `TestWasm.py` with `test_sym.yaml`.

## Integration Points
Covers split debug information handling for wasm modules served over GDB-remote.

## Risks
The encoded external filename is the key contract; changing it breaks symbol-file discovery.

## Test and Build Signals
The signal is indirect: dependent LLDB API tests should be able to materialize the fixture and observe the expected module, section, symbol, or debug-info behavior.
