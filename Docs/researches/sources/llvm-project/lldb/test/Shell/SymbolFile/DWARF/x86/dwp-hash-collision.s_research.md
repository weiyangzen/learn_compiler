# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwp-hash-collision.s

## Purpose
This test verifies LLDB's behavior when a DWP CU index contains a DWO ID/hash collision. LLDB should still find a type while reporting the ambiguous DWO ID in separate-debug-info diagnostics.

## Important APIs/Data Structures
The assembly emits a main object or DWP package with `.debug_info`, `.debug_abbrev`, `.debug_info.dwo`, `.debug_abbrev.dwo`, and `.debug_cu_index`. The CU index intentionally contains colliding signature data around `0xdeadbeefbaadf00d`.

## Control Flow
`llvm-mc --defsym MAIN=0` creates the main object and a second pass creates `%t.dwp`. LLDB runs `image lookup -t my_enum_type` followed by `image dump separate-debug-info`.

## Dependencies
Depends on `llvm-mc`, LLDB DWP index handling, and FileCheck.

## Integration Points
This integrates packaged split-debug lookup, hash collision diagnostics, type lookup, and `image dump separate-debug-info` reporting.

## Risks
Risks include treating the collision as fatal for all type lookup, silently selecting an arbitrary compile unit, or failing to report the diagnostic row.

## Test and Build Signals
Passing output includes one `my_enum_type` match and a separate-debug-info row reporting `multiple compile units with Dwo ID 0xdeadbeefbaadf00d`.
