# Research: sources/llvm-project/lld/test/COFF/Inputs/include1c.yaml

## Purpose
Companion include test object defining external symbol `bar` without a directive section. It provides a leaf object for include-chain validation.

## Important APIs/Data Structures
Uses an AMD64 `.text` code section and symbols `.text` and `bar`.

## Control Flow
If a previous object or archive rule includes this member, lld contributes `bar`; otherwise the object remains outside the link. There is no additional directive processing from this file.

## Dependencies
Depends on COFF archive extraction and symbol table handling, with inclusion driven by companion objects.

## Integration Points
Serves as a terminal fixture in include directive tests alongside include1a/b/d.

## Risks
Adding `.drectve` would change the graph; renaming `bar` would invalidate tests that assert exact inclusion.

## Test/Build Signals
Readobj/map/FileCheck output should confirm `bar` appears only when this file is deliberately included.

