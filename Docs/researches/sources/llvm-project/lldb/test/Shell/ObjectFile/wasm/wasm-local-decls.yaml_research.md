# Research: sources/llvm-project/lldb/test/Shell/ObjectFile/wasm/wasm-local-decls.yaml

## Purpose
no_locals has zero local declarations (1 byte for the count of 0). The first instruction should be at <+1>. with_locals has one local declaration (1 local of type i32 = 3 bytes). The first instruction should be at <+3>. It drives the LLDB shell-test path by running `yaml2obj %s -o %t.wasm` and related commands.

## Important APIs/Data Structures
- YAML top-level records: `FileHeader, Sections`.
- Named records include `name, no_locals, with_locals`.
- Test entry points are shell substitutions and tools such as `%lldb, -o, 2>&1, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 4 `RUN` commands and 18 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.
- Lit gating lines constrain execution: `REQUIRES: webassembly`.

## Dependencies
- LLVM lit substitutions
- `yaml2obj` for object synthesis
- `lldb`
- `FileCheck`
- `%lldb`

## Integration Points
- Feeds LLDB ObjectFile support for WebAssembly, especially module creation, section lists, symbol tables, and architecture/triple inference.
- The reportable behavior is not in the YAML itself but in how LLDB and LLVM tools interpret the encoded headers, sections, symbols, and debug records.

## Risks
- Because expected output is checked textually, harmless formatting changes in LLDB can break the test even when parser semantics remain correct.
- Offsets, sizes, virtual addresses, section characteristics, and string table indexes are tightly coupled; changing one field can invalidate the synthesized object.
- Platform or feature gating must stay aligned with the tools available in the lit environment.

## Test and Build Signals
- Primary build/test signal: run the file under lit so `yaml2obj %s -o %t.wasm` and the subsequent `RUN` lines execute.
- Embedded assertions look for 18 checked output lines, including `dis -n no_locals`.
- Configuration signals: `REQUIRES: webassembly`.
