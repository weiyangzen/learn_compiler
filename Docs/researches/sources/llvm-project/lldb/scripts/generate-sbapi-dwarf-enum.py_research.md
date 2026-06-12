# Research: sources/llvm-project/lldb/scripts/generate-sbapi-dwarf-enum.py

## Purpose
This script generates the public `SBLanguages.h` API header from LLVM's `Dwarf.def` language-name definitions. It maps DWARF language constants into LLDB `SBSourceLanguageName` enum values.

## Important APIs/data structures
`HEADER` and `FOOTER` are emitted verbatim around generated enum entries. `REGEX` matches `HANDLE_DW_LNAME(value, name, "comment", ...)` lines. `emit_enum(input, output)` reads the input file, creates the output directory, and writes enum comments and values.

## Control flow
`main` parses an input path and `--output/-o`. `emit_enum` scans each input line; matching lines produce a documentation comment and `eLanguageName<Name> = <value>,` entry. Nonmatching lines are ignored.

## Dependencies
The script uses standard `argparse`, `re`, and `os`. It depends on the input format used by `llvm/BinaryFormat/Dwarf.def`.

## Integration points
`source/API/CMakeLists.txt` wires this script into a custom command and target named `lldb-sbapi-dwarf-enums`; `liblldb` depends on the generated header.

## Risks
Input format changes in `Dwarf.def` can silently drop enum entries because nonmatching lines are skipped. The script does not validate that at least one enum was emitted. The generated include guard name is fixed and must remain compatible with public headers.

## Test/build signals
The build signal is successful generation of `${LLDB_OBJ_DIR}/include/lldb/API/SBLanguages.h` and successful compilation of `liblldb`/public API consumers that include it.
