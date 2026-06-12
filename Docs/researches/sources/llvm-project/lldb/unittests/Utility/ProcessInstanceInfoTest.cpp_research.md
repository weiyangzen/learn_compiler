# Research: sources/llvm-project/lldb/unittests/Utility/ProcessInstanceInfoTest.cpp

## Purpose
Tests detailed process-instance dumping, table formatting, user/group name resolution, invalid ID display, and name matching.

## Important APIs/Data Structures
Uses `ProcessInstanceInfo`, `ProcessInstanceInfoMatch`, `ProcessInfo`, `ArchSpec`, `StreamString`, `UserIDResolver`, `FileSpec`, and `NameMatch`. A `DummyUserIDResolver` returns names for odd IDs and no name for even IDs.

## Control Flow
Dump tests set pid/name/arch and user/group/effective IDs, then compare exact multi-line output. Table tests exercise verbose and non-verbose headers/rows. Match tests configure executable basename matching and verify empty match criteria behave as a wildcard.

## Dependencies
Depends on `ArchSpec.h`, `ProcessInfo.h`, `StreamString.h`, `UserIDResolver.h`, LLVM `Twine`, `<optional>`, and GTest.

## Integration Points
Used by platform process listing, attach selection, and command output formatting.

## Risks
Output is exact-column sensitive. User/group resolution fallback behavior differs for valid but unresolved IDs.

## Test/Build Signals
Included in `UtilityTests`; failures indicate process table formatting, resolver integration, or matching behavior changed.
