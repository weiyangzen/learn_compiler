# Research: sources/llvm-project/lld/test/COFF/Inputs/defaultlib.yaml

## Purpose
Defines a COFF object containing a `.drectve` default library directive.

## Important APIs/Data Structures
Contains an AMD64 `.drectve` section with hex for ` /DEFAULTLIB:default.lib` and a matching static section symbol.

## Control Flow
`yaml2obj` creates an object whose directive section asks the linker to search `default.lib`.

## Dependencies
Depends on COFF YAML and lld's `.drectve` parser.

## Integration Points
Used by tests for default library discovery, directive parsing, or `/nodefaultlib` behavior.

## Risks
The directive is encoded as hex; changing size or checksum without consistency can corrupt the fixture.

## Test/Build Signals
Signals include YAML conversion and linker diagnostics/search behavior involving `default.lib`.
