# Research: sources/llvm-project/lld/test/COFF/Inputs/oldname.yaml

## Purpose
Fixture for weak external or `/alternatename`-style old-name behavior. It contains undefined `exportfn1` and weak external `exportfn1_alias` plus an empty directive section.

## Important APIs/Data Structures
Uses `IMAGE_FILE_MACHINE_UNKNOWN`, `.drectve`, external symbol `exportfn1`, and weak external symbol `exportfn1_alias`.

## Control Flow
lld reads symbol-table weak external metadata and resolves aliases or old-name mappings according to the parent test. The unknown machine type keeps focus on symbol semantics rather than code generation.

## Dependencies
Depends on COFF weak external symbol support and directive/alias handling in lld.

## Integration Points
Used by tests around export old names, weak aliases, or alternate names.

## Risks
Weak-external auxiliary data may be implicit in omitted YAML details; changing storage class to external would remove the behavior under test.

## Test/Build Signals
Expected checks show `exportfn1_alias` resolving through `exportfn1` or participating in the specific old-name diagnostic/output.

