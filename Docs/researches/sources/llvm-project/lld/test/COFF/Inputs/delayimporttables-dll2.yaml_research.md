# Research: sources/llvm-project/lld/test/COFF/Inputs/delayimporttables-dll2.yaml

## Purpose
Defines a second small DLL object exporting `left` and `right` for delay-import table tests.

## Important APIs/Data Structures
Contains `.drectve` directives for default libraries and `/EXPORT:left /EXPORT:right`, a `.text$mn` section with functions plus `DllMain`, and external symbols `left`, `right`, and `DllMain`.

## Control Flow
The object is materialized with `yaml2obj` and linked as a DLL or import-library source for tests involving multiple delayed libraries.

## Dependencies
Depends on COFF YAML, directive parsing, PE exports, and delay-load table generation.

## Integration Points
Complements `delayimporttables-dll1.yaml` in tests verifying per-DLL delay import descriptors.

## Risks
Export names and offsets are part of expected table contents. Byte/directive mismatches can produce confusing linker failures.

## Test/Build Signals
Signals include successful conversion/linking and `llvm-readobj` checks of delay import descriptors.
