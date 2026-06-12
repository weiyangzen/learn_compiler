# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/Inputs/dwp-str-offsets-dwarf64-exe.yaml

## Purpose
This YAML fixture defines a synthetic x86_64 executable that references split DWARF data, paired with a DWP fixture containing DWARF64 string offsets.

## Important APIs/Data Structures
The ELF executable contains `.eh_frame`, `.text`, `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_gnu_pubnames`, `.debug_gnu_pubtypes`, `.debug_line`, `.debug_line_str`, `debug_str`, and `debug_addr`. It defines a global `main` symbol at `0x201160`.

## Control Flow
The `.text` section contains a minimal `main` implementation. Test control flow loads the executable in LLDB, follows its split-DWARF reference to the DWP, and resolves debug names/types.

## Dependencies
It depends on `yaml2obj`, LLDB ELF loading, and LLDB split-DWARF lookup rules. It must remain synchronized with `dwp-str-offsets-dwarf64-dwp.yaml`.

## Integration Points
It integrates executable debug-info loading with external DWP package lookup, GNU pubnames/pubtypes handling, address tables, and string-offset resolution.

## Risks
The executable and DWP fixtures are coupled by IDs, names, and offsets. If one changes independently, LLDB may fail to find the DWO contribution or decode strings.

## Test and Build Signals
Successful tests load `main`, resolve associated debug info from the DWP package, and avoid diagnostics about malformed DWARF64 string offsets.
