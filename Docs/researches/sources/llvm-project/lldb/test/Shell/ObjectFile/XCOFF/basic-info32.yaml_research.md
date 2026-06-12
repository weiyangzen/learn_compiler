# Research: sources/llvm-project/lldb/test/Shell/ObjectFile/XCOFF/basic-info32.yaml

## Purpose
It drives the LLDB shell-test path by running `yaml2obj %s -o %t` and related commands. It validates baseline object metadata such as architecture, UUID/triple, sections, and module identity.

## Important APIs/Data Structures
- YAML top-level records: `FileHeader, Sections, StringTable`.
- Named records include `.text, .data, .bss, .loader, .dwline, .dwinfo, .dwabrev`.
- Symbol/export/debug names visible in the fixture include `Name: .text, Name: .data, Name: .bss, Name: .loader, Name: .dwline, Name: .dwinfo, Name: .dwabrev`.
- Test entry points are shell substitutions and tools such as `lldb-test, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 2 `RUN` commands and 27 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.

## Dependencies
- LLVM lit substitutions
- `yaml2obj` for object synthesis
- `lldb-test`
- `lldb`
- `FileCheck`

## Integration Points
- Feeds LLDB ObjectFile support for XCOFF, especially module creation, section lists, symbol tables, and architecture/triple inference.
- The reportable behavior is not in the YAML itself but in how LLDB and LLVM tools interpret the encoded headers, sections, symbols, and debug records.

## Risks
- Because expected output is checked textually, harmless formatting changes in LLDB can break the test even when parser semantics remain correct.
- Offsets, sizes, virtual addresses, section characteristics, and string table indexes are tightly coupled; changing one field can invalidate the synthesized object.

## Test and Build Signals
- Primary build/test signal: run the file under lit so `yaml2obj %s -o %t` and the subsequent `RUN` lines execute.
- Embedded assertions look for 27 checked output lines, including `Plugin name: xcoff`.
