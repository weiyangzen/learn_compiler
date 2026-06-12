# Research: sources/llvm-project/lldb/test/Shell/ObjectFile/PECOFF/settings-abi-i686.yaml

## Purpose
Check that i386 executables can be opened in both ABI modes. I386 executables are special in the sense that the PECOFF object file plugin returns two architectures for them, i386 and i686, which causes more elaborate comparisons to be run against the Platform plugin's It drives the LLDB shell-test path by running `yaml2obj %s -o %t` and related commands.

## Important APIs/Data Structures
- YAML top-level records: `OptionalHeader, header, sections, symbols`.
- Architecture/header signal: `Machine:         IMAGE_FILE_MACHINE_I386`.
- Named records include `.text, .data, .debug_info`.
- Test entry points are shell substitutions and tools such as `%lldb, -f, FileCheck, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 7 `RUN` commands and 2 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.

## Dependencies
- LLVM lit substitutions
- `yaml2obj` for object synthesis
- `lldb`
- `FileCheck`
- `%lldb`

## Integration Points
- Feeds LLDB ObjectFile support for PE/COFF, especially module creation, section lists, symbol tables, and architecture/triple inference.
- The reportable behavior is not in the YAML itself but in how LLDB and LLVM tools interpret the encoded headers, sections, symbols, and debug records.

## Risks
- Because expected output is checked textually, harmless formatting changes in LLDB can break the test even when parser semantics remain correct.
- Offsets, sizes, virtual addresses, section characteristics, and string table indexes are tightly coupled; changing one field can invalidate the synthesized object.

## Test and Build Signals
- Primary build/test signal: run the file under lit so `yaml2obj %s -o %t` and the subsequent `RUN` lines execute.
- Embedded assertions look for 2 checked output lines, including `image list --triple --basename`.
