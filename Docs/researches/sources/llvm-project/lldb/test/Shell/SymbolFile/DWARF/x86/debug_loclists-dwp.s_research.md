# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_loclists-dwp.s

## Purpose
This test verifies `.debug_loclists.dwo` resolution through a `.dwp` package and CU index rather than a loose DWO. The main object and package are produced from the same assembly with different preprocessor symbols.

## Important APIs/Data Structures
Important structures include the main `.debug_info` skeleton, `.debug_addr`, `.debug_rnglists`, DWO debug sections, and `.debug_cu_index` rows describing offsets and sizes. Variables `x0` and `x1` exercise package-based loclist lookup.

## Control Flow
`llvm-mc` assembles a main object with `--defsym MAIN=0`, then assembles `%t.dwp` without that symbol. LLDB opens the main object, discovers the DWP, and runs `image lookup -v -s lookup_loclists`.

## Dependencies
Depends on `llvm-mc`, LLDB DWP discovery/index parsing, and FileCheck.

## Integration Points
This integrates DWP package lookup, CU index row interpretation, split-unit loading, `.debug_addr`, and variable location-list decoding.

## Risks
Risks include selecting the wrong CU-index row, miscomputing packaged section offsets, or failing when the loose DWO is absent but DWP is present.

## Test and Build Signals
Passing signals are `x0` in RAX over `[0x0-0x3)` and `x1` in RDX over `[0x2-0x4)` from the packaged loclists data.
