# Research: sources/llvm-project/lld/test/COFF/Inputs/delayimporttables-dll1.yaml

## Purpose
Defines a small DLL object exporting `one` and `two` for delay-import table tests.

## Important APIs/Data Structures
Contains `.drectve` directives for default libraries and `/EXPORT:one /EXPORT:two`, a `.text$mn` section with two functions and `DllMain`, and external symbols `one`, `two`, and `DllMain`.

## Control Flow
`yaml2obj` creates a DLL input; tests build import libraries or link delay-import consumers and inspect generated delay import tables.

## Dependencies
Depends on COFF YAML, directive parsing, PE export generation, and delay-load support.

## Integration Points
Used with `delayimporttables-dll2.yaml` to test multiple delayed DLLs and symbol ordering.

## Risks
Directive hex and symbol offsets must match the function bytes. Changing export names changes expected delay-table entries.

## Test/Build Signals
Signals include YAML conversion, successful DLL/import-library creation, and delay import table inspection.
