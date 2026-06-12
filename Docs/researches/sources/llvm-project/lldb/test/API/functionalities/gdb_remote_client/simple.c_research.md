# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/simple.c

## Purpose
Small C source used to produce the WebAssembly module represented by `simple.yaml`.

## Important APIs and Data Structures
Defines simple exported functions that compile to wasm and generate DWARF for function names, call frames, and locals.

## Control Flow
The comments in the wasm test describe compiling this file with clang for wasm and converting the result with `obj2yaml`; the checked-in YAML is what the test consumes.

## Dependencies
Depends on a wasm-capable clang/linker only when regenerating the fixture; the test itself consumes the listed YAML.

## Integration Points
Serves as source-level context for `TestWasm.py` variable and breakpoint expectations.

## Risks
Changing function names or locals requires regenerating `simple.yaml` and updating fake call-stack/local-memory expectations.

## Test and Build Signals
The signal is indirect: wasm tests should still resolve the `add` breakpoint and locals `a` and `b`.
