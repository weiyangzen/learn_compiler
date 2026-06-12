# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-file-statics-b.yaml

## Purpose
Companion AMD64 COFF YAML object for file-static PDB tests. It represents another translation unit with its own static variable and function/debug records.

## Important APIs/Data Structures
Contains `.drectve`, `.debug$S`, `.debug$T`, `.bss`, COMDAT `.text$mn`, `.xdata`, `.pdata`, static symbol `?y@@3HA`, external/defined functions including `?a@@YAXH@Z` and `?b@@YAXH@Z`, and CodeView line/type records.

## Control Flow
When linked with the `a` fixture, lld merges CodeView records into one PDB while preserving file ownership for static variable `y` and function-level debug scopes.

## Dependencies
Depends on CodeView/PDB merging, COFF COMDAT handling, and correct treatment of static versus external symbols.

## Integration Points
Used directly with `pdb-file-statics-a.yaml` to validate PDB globals and file static disambiguation.

## Risks
Because it mirrors the first fixture, accidental copy/paste of symbol names can collapse the scenario. Record offsets and type indexes are fragile.

## Test/Build Signals
Expected PDB inspection shows `y` as a file-static distinct from `x`, with correct function/global records after linking both objects.

