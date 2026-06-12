# Research: sources/llvm-project/lldb/include/lldb/Utility/UserID.h

## Purpose
Defines `UserID`, LLDB's small wrapper for stable object IDs used across debugger entities.

## Important APIs/Data Structures
`UserID` stores `lldb::user_id_t m_uid`, defaults to `LLDB_INVALID_UID`, and exposes `GetID`, `SetID`, and equality/ordering operators.

## Control Flow
Objects embed a `UserID`, initialize it with an invalid or assigned ID, and expose it for lookup or comparison. The type has no allocation or virtual behavior.

## Dependencies
Depends on `lldb-defines.h` for invalid UID constants and `lldb-types.h` through that include chain.

## Integration Points
Used by breakpoints, modules, variables, value objects, and other LLDB model objects that need stable numeric identities.

## Risks
The wrapper does not enforce uniqueness or validity beyond the sentinel value. Callers must avoid comparing IDs across domains where numeric ranges are not shared.

## Test/Build Signals
Tests should cover default invalid state, assignment, comparisons, and integration with maps/lookup tables.
