# Research: sources/llvm-project/lldb/test/Shell/ObjectFile/PECOFF/dwarf-gnu-debuglink-pdb-buildid.yaml

## Purpose
This test produces a stripped version of the object file and adds a gnu-debuglink section to it linking to the unstripped version of the object file. Then the unstripped version is stripped to keep only debug info to cause its crc to change. In this case the object files still have the It drives the LLDB shell-test path by running `yaml2obj %s -o %t` and related commands. The scenario focuses on GNU debug link discovery and whether LLDB finds or rejects external debug data as encoded by the fixture. It carries DWARF-related sections so ObjectFile and SymbolFile integration can be exercised without compiling live binaries.

## Important APIs/Data Structures
- YAML top-level records: `OptionalHeader, header, sections, symbols`.
- Architecture/header signal: `Machine:         IMAGE_FILE_MACHINE_AMD64`.
- Named records include `.debug_info, .text, .data, .buildid`.
- Symbol/export/debug names visible in the fixture include `Name: .debug_info`.
- Test entry points are shell substitutions and tools such as `lldb-test, llvm-objcopy, llvm-strip, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 4 `RUN` commands and 2 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.

## Dependencies
- LLVM lit substitutions
- `yaml2obj` for object synthesis
- `lldb-test`
- `lldb`
- `llvm-objcopy`
- `llvm-strip`
- `FileCheck`

## Integration Points
- Feeds LLDB ObjectFile support for PE/COFF, especially module creation, section lists, symbol tables, and architecture/triple inference.
- The reportable behavior is not in the YAML itself but in how LLDB and LLVM tools interpret the encoded headers, sections, symbols, and debug records.

## Risks
- Because expected output is checked textually, harmless formatting changes in LLDB can break the test even when parser semantics remain correct.
- Offsets, sizes, virtual addresses, section characteristics, and string table indexes are tightly coupled; changing one field can invalidate the synthesized object.

## Test and Build Signals
- Primary build/test signal: run the file under lit so `yaml2obj %s -o %t` and the subsequent `RUN` lines execute.
- Embedded assertions look for 2 checked output lines, including `Name: .debug_info`.
