# Research: sources/llvm-project/lld/test/COFF/Inputs/export.yaml

## Purpose
Defines a COFF object with multiple exportable symbols and a `.drectve` export directive for `exportfn3`.

## Important APIs/Data Structures
Contains AMD64 `.text` bytes, `.drectve` hex for `/export:exportfn3`, symbols `_DllMainCRTStartup`, `exportfn1`, `exportfn2`, `exportfn3`, and `?mangled@@YAHXZ`.

## Control Flow
`yaml2obj` materializes exact symbol offsets and directives; linker tests inspect export selection and decorated-name behavior.

## Dependencies
Depends on COFF YAML and directive parsing.

## Integration Points
Used by export tests that need stable raw object layout rather than compiler output.

## Risks
Several symbols share offsets intentionally. The directive hex comment documents expected text; edits must keep bytes and symbol names aligned.

## Test/Build Signals
Signals include YAML conversion and export-table checks for directed and mangled exports.
