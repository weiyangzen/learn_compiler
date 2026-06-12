# Research: sources/llvm-project/bolt/test/X86/Inputs/pre-aggregated-buildid.txt

## Purpose
This profile fixture tests build-id-qualified addresses in BOLT pre-aggregated profiles. It models profile edges that refer to both local and external code locations.

## Important APIs/Data Structures
The file contains `B` branch records and an `F` fallthrough record. Address operands include build-id prefixes such as `deadbeefaabbccdd:` and `cafebabe01234567:` as well as unqualified local addresses.

## Control Flow
There is no runtime flow in the file. Parser flow identifies each record type, splits build-id and address components, records counts, and later resolves the entries against the current binary or external-code maps.

## Dependencies
The fixture depends on BOLT support for build-id-qualified profile addresses, hexadecimal parsing, and fallthrough edge records. The consuming test must provide expectations for which build-id corresponds to the rewritten binary.

## Integration Points
This file integrates with cross-binary profile matching and external call/branch attribution. It verifies that BOLT can keep module identity separate from numeric addresses.

## Risks
Dropping build IDs can accidentally attach external samples to local functions with the same numeric address. Conversely, requiring a build-id match for all records can drop valid local unqualified data.

## Test/Build Signals
Signals include successful parser acceptance, correct separation of local and build-id-qualified addresses, and expected imported counts for `B` and `F` records.
