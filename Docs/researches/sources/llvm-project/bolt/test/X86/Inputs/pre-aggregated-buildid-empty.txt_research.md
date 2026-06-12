# Research: sources/llvm-project/bolt/test/X86/Inputs/pre-aggregated-buildid-empty.txt

## Purpose
This pre-aggregated profile fixture tests address records where the build-id field is explicitly empty. It checks that BOLT can distinguish empty build-id syntax from ordinary raw addresses.

## Important APIs/Data Structures
The file uses `B` and `F` profile records whose addresses include colon forms, such as `:400ad1` and `:401170`. The important data structure is the build-id-qualified address grammar with an empty qualifier before the colon.

## Control Flow
There is no executable control flow. The parser reads each edge record, normalizes empty-build-id address operands, and attaches counts or fallthrough information to the corresponding binary addresses.

## Dependencies
The fixture depends on BOLT's pre-aggregated profile parser and address normalization logic. It also depends on the test binary having addresses that correspond to the numeric portions of the records.

## Integration Points
This input integrates with profile import for binaries where local addresses may be represented with an empty build-id prefix. It is adjacent to the regular build-id and basic profile fixtures.

## Risks
An empty build-id prefix could be rejected as malformed or treated as an external module with an empty name. Either behavior would prevent profile counts from reaching local binary functions.

## Test/Build Signals
Signals are successful parsing, no bad-build-id diagnostics, and imported branch/fallthrough counts matching the numeric addresses after the empty prefix is stripped.
