# Research: sources/llvm-project/lldb/test/Shell/ObjectFile/wasm/unified-debug-sections.yaml

## Purpose
This test checks that SymbolVendorWasm correctly loads DWARF debug sections that have been stripped out into a separated Wasm module. The original Wasm module contains a "external_debug_info" custom section with the absolute or relative path of the debug module. It drives the LLDB shell-test path by running `rm -rf %t` and related commands. It emphasizes section enumeration, naming, typing, and address/size reporting.

## Important APIs/Data Structures
- YAML top-level records: `FileHeader, Sections`.
- Named records include `code, .debug_info, .debug_abbrev, .debug_line, .debug_str, external_debug_info`.
- Symbol/export/debug names visible in the fixture include `Name: code, Name: .debug_info, Name: .debug_abbrev, Name: .debug_line, Name: .debug_str`.
- Test entry points are shell substitutions and tools such as `cd, lldb-test, mkdir, rm, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 6 `RUN` commands and 33 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.

## Dependencies
- LLVM lit substitutions
- `yaml2obj` for object synthesis
- `lldb-test`
- `lldb`
- `FileCheck`

## Integration Points
- Feeds LLDB ObjectFile support for WebAssembly, especially module creation, section lists, symbol tables, and architecture/triple inference.
- The reportable behavior is not in the YAML itself but in how LLDB and LLVM tools interpret the encoded headers, sections, symbols, and debug records.

## Risks
- Because expected output is checked textually, harmless formatting changes in LLDB can break the test even when parser semantics remain correct.
- Offsets, sizes, virtual addresses, section characteristics, and string table indexes are tightly coupled; changing one field can invalidate the synthesized object.

## Test and Build Signals
- Primary build/test signal: run the file under lit so `rm -rf %t` and the subsequent `RUN` lines execute.
- Embedded assertions look for 33 checked output lines, including `Plugin name: wasm`.
