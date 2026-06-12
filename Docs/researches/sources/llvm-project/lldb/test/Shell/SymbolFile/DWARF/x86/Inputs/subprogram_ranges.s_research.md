# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/Inputs/subprogram_ranges.s

## Purpose
This assembly fixture provides a function with debug ranges and variable location lists for tests of subprogram range handling.

## Important APIs/Data Structures
It defines `main`, global `i`, `.debug_loc` entries for variable `var` changing stack values from 3 to 5, a subprogram DIE using `DW_AT_ranges`, frame base, and GNU call-site marker attributes.

## Control Flow
The program writes to `i`, returns, and carries location-list transitions across labels. The file is normally consumed by tests that assemble/link it and inspect ranges or variables.

## Dependencies
It depends on x86_64 assembly, DWARF v4 sections, and any consuming LLDB test harness.

## Integration Points
The fixture feeds LLDB range parsing, lexical/function block construction, and variable location-list evaluation tests.

## Risks
Label arithmetic in `.debug_loc` and `.debug_ranges` must stay aligned with instruction labels. Reordering code without updating debug sections breaks the fixture.

## Test and Build Signals
There are no local RUN lines. Consuming tests should observe correct subprogram ranges and location-dependent values for `var`.
