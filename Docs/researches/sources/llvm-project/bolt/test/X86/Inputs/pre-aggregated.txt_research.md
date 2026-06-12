# Research: sources/llvm-project/bolt/test/X86/Inputs/pre-aggregated.txt

## Purpose
This is a compact pre-aggregated profile fixture using unqualified raw addresses. It provides a baseline valid profile without build-id prefixes.

## Important APIs/Data Structures
The file contains branch `B` records and a fallthrough `F` record, each with hexadecimal source and destination addresses plus counts and auxiliary fields. The important structure is the minimal address-only form of BOLT's pre-aggregated profile grammar.

## Control Flow
There is no executable flow. BOLT reads the profile records sequentially, parses addresses and counts, and builds edge-count information for matching binary basic blocks.

## Dependencies
The fixture depends on BOLT's pre-aggregated profile parser and a test binary whose address map includes the listed addresses. It does not depend on symbol names or build IDs.

## Integration Points
This file integrates with sample/edge profile import, CFG edge weighting, and tests that compare basic pre-aggregated input against build-id-qualified variants.

## Risks
Raw addresses are ambiguous across binaries, so using this fixture with the wrong binary can produce dropped or misattached profile data. Parser leniency around missing colons or field counts could mask malformed variants.

## Test/Build Signals
Signals include clean profile parsing, expected branch and fallthrough counts, and no diagnostics for build-id handling because none is present.
