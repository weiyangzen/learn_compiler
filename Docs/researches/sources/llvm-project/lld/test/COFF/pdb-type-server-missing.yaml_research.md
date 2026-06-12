# Research: sources/llvm-project/lld/test/COFF/pdb-type-server-missing.yaml

## Purpose
Checks graceful, configurable diagnostics for missing PDB type servers referenced by `/Zi` object files.

## Important APIs/Data Structures
`yaml2obj`, `lld-link -debug`, `-debug:ghash`, `/ignore:4099`, `/WX`, `FileCheck`, and `LF_TYPESERVER2`.

## Control Flow
Two objects referencing the same absent type server are linked under normal warning mode, ghash mode, ignored-warning mode, warnings-as-errors mode, and ignored-plus-WX mode. Each command checks whether LNK4099-style output appears or is suppressed.

## Dependencies
Uses COFF YAML fixtures, type-server probing, Windows error-code substitution, and LLD diagnostic policy.

## Integration Points
Connects type-server debug loading with user-facing warning controls used for MSVC compatibility.

## Risks
Repeated missing type-server references can spam diagnostics, ignore flags can be bypassed, or `/WX` can fail to promote warnings consistently.

## Test/Build Signals
The test expects warning text with `%errc_ENOENT`, no output under `/ignore:4099`, and an error under `/WX` unless ignored.
