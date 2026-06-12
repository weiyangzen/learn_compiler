# Research: sources/llvm-project/lldb/test/Shell/ObjectFile/wasm/embedded-debug-sections.yaml

## Purpose
It drives the LLDB shell-test path by running `yaml2obj %s -o %t` and related commands. It emphasizes section enumeration, naming, typing, and address/size reporting.

## Important APIs/Data Structures
- YAML top-level records: `FileHeader, Sections`.
- Named records include `code, .debug_info, .debug_abbrev, .debug_line, .debug_str, .debug_abbrev.dwo, .debug_info.dwo, .debug_line.dwo, .debug_line_str.dwo, .debug_loc.dwo` and more.
- Symbol/export/debug names visible in the fixture include `Name: code, Name: .debug_info, Name: .debug_abbrev, Name: .debug_line, Name: .debug_str, Name: .debug_abbrev.dwo, Name: .debug_info.dwo, Name: .debug_line.dwo` and more.
- Test entry points are shell substitutions and tools such as `lldb-test, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 2 `RUN` commands and 88 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.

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
- Primary build/test signal: run the file under lit so `yaml2obj %s -o %t` and the subsequent `RUN` lines execute.
- Embedded assertions look for 88 checked output lines, including `Plugin name: wasm`.
