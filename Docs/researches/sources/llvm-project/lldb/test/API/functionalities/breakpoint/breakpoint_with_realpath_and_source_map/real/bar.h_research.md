# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_with_realpath_and_source_map/real/bar.h

## Purpose
- This header participates in LLDB breakpoint functionality coverage for real.
- It declares or defines header-level function symbols `bar` used by the including fixture source.

## Important APIs/Data Structures
- Header-level functions: `bar`.

## Control Flow
- The header is included into a fixture translation unit; inline bodies execute when called and contribute source-line/debug-info entries for LLDB to bind.

## Dependencies
- Depends on inclusion by the local fixture and compilation through the sibling Makefile.

## Integration Points
- Used to validate LLDB breakpoint resolution against header file paths, including realpath, symlink, or source-map cases where present.
- Breakpoint marker lines include `return 2; // Set break point at this line.`.

## Risks
- Header path spelling and line numbers are part of the test contract; moving code or changing symlinked copies can alter breakpoint binding.

## Test and Build Signals
- Build signal: including fixture compiles; test signal: LLDB binds file/line breakpoints to the intended header locations.
