# Research: sources/llvm-project/lldb/test/Shell/ObjectFile/MachO/symtab.yaml

## Purpose
Tests that the symbol table properly merges the two entries for global_constant, even when the debug symbol comes last. It drives the LLDB shell-test path by running `mkdir -p %t` and related commands.

## Important APIs/Data Structures
- YAML top-level records: `FileHeader, LoadCommands, LinkEditData`.
- Named records include `_, _mh_execute_header, main`.
- Test entry points are shell substitutions and tools such as `%lldb, mkdir, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 3 `RUN` commands and 2 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.

## Dependencies
- LLVM lit substitutions
- `yaml2obj` for object synthesis
- `lldb`
- `FileCheck`
- `%lldb`

## Integration Points
- Feeds LLDB ObjectFile support for Mach-O, especially module creation, section lists, symbol tables, and architecture/triple inference.
- The reportable behavior is not in the YAML itself but in how LLDB and LLVM tools interpret the encoded headers, sections, symbols, and debug records.

## Risks
- Because expected output is checked textually, harmless formatting changes in LLDB can break the test even when parser semantics remain correct.
- Offsets, sizes, virtual addresses, section characteristics, and string table indexes are tightly coupled; changing one field can invalidate the synthesized object.

## Test and Build Signals
- Primary build/test signal: run the file under lit so `mkdir -p %t` and the subsequent `RUN` lines execute.
- Embedded assertions look for 2 checked output lines, including `global_constant`.
