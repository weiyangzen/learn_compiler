# Research: sources/llvm-project/lldb/test/Shell/ObjectFile/PECOFF/symbols-export-table.yaml

## Purpose
Checks that the symtab contains both symbols from the export table and the COFF symbol table. Test file generated with: clang -O2 --target=x86_64-windows-msvc test.c -nostdlib -c -o test.obj It drives the LLDB shell-test path by running `yaml2obj %s -o %t` and related commands. It covers export directory handling and symbol synthesis from PE export metadata.

## Important APIs/Data Structures
- YAML top-level records: `OptionalHeader, header, sections, symbols`.
- Architecture/header signal: `Machine:         IMAGE_FILE_MACHINE_AMD64`.
- Named records include `.text, .rdata, .data, entry, exportFunc, aliasFunc, exportInt, aliasInt, internalInt`.
- Test entry points are shell substitutions and tools such as `lldb-test, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 2 `RUN` commands and 13 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.

## Dependencies
- LLVM lit substitutions
- `yaml2obj` for object synthesis
- `lldb-test`
- `lldb`
- `FileCheck`

## Integration Points
- Feeds LLDB ObjectFile support for PE/COFF, especially module creation, section lists, symbol tables, and architecture/triple inference.
- The reportable behavior is not in the YAML itself but in how LLDB and LLVM tools interpret the encoded headers, sections, symbols, and debug records.

## Risks
- Because expected output is checked textually, harmless formatting changes in LLDB can break the test even when parser semantics remain correct.
- Offsets, sizes, virtual addresses, section characteristics, and string table indexes are tightly coupled; changing one field can invalidate the synthesized object.

## Test and Build Signals
- Primary build/test signal: run the file under lit so `yaml2obj %s -o %t` and the subsequent `RUN` lines execute.
- Embedded assertions look for 13 checked output lines, including `UserID DSX Type       File Address/Value {{.*}} Size            Flags           Name`.
