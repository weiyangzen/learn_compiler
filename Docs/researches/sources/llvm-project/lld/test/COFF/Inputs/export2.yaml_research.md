# Research: sources/llvm-project/lld/test/COFF/Inputs/export2.yaml

## Purpose
Provides a second export fixture with a single mangled external symbol.

## Important APIs/Data Structures
Contains AMD64 `.text` bytes and external `?mangled2@@YAHXZ` at offset zero.

## Control Flow
Converted with `yaml2obj` and linked with other export fixtures to test multiple object contributions or decorated names.

## Dependencies
Depends on COFF YAML and symbol-table handling.

## Integration Points
Complements `export.yaml` in export-list tests.

## Risks
Changing the mangled spelling affects exact export expectations. The object lacks `.drectve` by design.

## Test/Build Signals
Signals include YAML conversion and linker export/symbol checks.
