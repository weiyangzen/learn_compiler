# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/MisleadingIdentifierCheck.cpp

## Purpose
Implements a check that warns when identifiers contain right-to-left Unicode code points that can make source code visually misleading.

## Important APIs/Data Structures
The file contains hard-coded Unicode 14.0 derived bidi-class ranges for unassigned Arabic-letter (`AL`), unassigned right-to-left (`R`), and assigned `R` code points. `hasRTLCharacters` decodes an identifier as UTF-8 and tests each code point.

## Control Flow
`registerMatchers` binds all named declarations. `check` extracts the declaration's `IdentifierInfo`, scans its spelling, and emits a diagnostic at the declaration when any RTL code point is found. Invalid UTF-8 conversion stops scanning.

## Dependencies
Uses LLVM UTF conversion helpers and clang AST matcher support through the header/base class.

## Integration Points
Registered as `misc-misleading-identifier`. The check operates on AST declaration identifiers rather than raw source text.

## Risks
The Unicode tables are embedded and may need updates when Unicode data changes. Stopping on malformed UTF-8 can miss later characters. Only declarations with `IdentifierInfo` are checked.

## Test/Build Signals
Tests should include identifiers from RTL ranges, non-RTL Unicode identifiers, malformed sequences if representable, and declarations without ordinary identifiers.
