# Research: sources/llvm-project/bolt/test/X86/Inputs/pre-aggregated-basic.txt

## Purpose
This text fixture is a small valid pre-aggregated profile input. It supplies sample records, branch records, a fallthrough record, and external-address forms for BOLT profile import tests.

## Important APIs/Data Structures
The file starts with `E cycles`, followed by `S` sample records and `B`/`F` edge records. Records use both plain addresses and colon-prefixed address forms, plus module-qualified external addresses such as `deadbeefaabbccdd:7f36d18d60c0` and `cafebabe01234567:7f36d18f2ce0`.

## Control Flow
There is no executable flow. Parser flow reads the event kind, accumulates address samples, then parses branch and fallthrough edges with counts and auxiliary fields. The resulting profile can be matched to binary addresses and external references.

## Dependencies
The fixture depends on BOLT's pre-aggregated profile grammar, hexadecimal address parsing, and support for build-id-qualified external addresses. It is consumed by tests that provide a target binary address space.

## Integration Points
This file integrates with BOLT's sample profile reader, branch profile aggregation, fallthrough detection, and external symbol/address handling. It is a compact baseline for comparing malformed and build-id-specific variants.

## Risks
Address-prefix handling is easy to parse inconsistently: `:400bbc`, `400bbc`, and build-id-qualified forms have different meanings. Misparsing fallthrough `F` records as normal branches can distort CFG weights.

## Test/Build Signals
Signals include successful profile parsing, correct event type `cycles`, expected sample counts, and branch/fallthrough edges attached to matching binary addresses without malformed-input diagnostics.
