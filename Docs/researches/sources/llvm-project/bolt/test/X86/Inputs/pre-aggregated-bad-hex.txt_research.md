# Research: sources/llvm-project/bolt/test/X86/Inputs/pre-aggregated-bad-hex.txt

## Purpose
This text fixture is a negative test for BOLT pre-aggregated profile parsing. It contains a branch record with a non-hexadecimal address token.

## Important APIs/Data Structures
The file has one profile record: `B notahex 200 1 0`. The important structure is the pre-aggregated branch-line format, where `B` identifies a branch edge followed by source address, destination address, count, and misprediction or flags field.

## Control Flow
There is no executable control flow. Parser control should read the `B` record, attempt to parse the source address, detect that `notahex` is invalid hexadecimal input, and reject the record.

## Dependencies
The fixture depends on BOLT's profile reader and address parser. It does not depend on any binary source except through the test that invokes the parser.

## Integration Points
The integration point is diagnostic handling for malformed pre-aggregated profile files. It verifies that invalid address text is caught before profile data is attached to binary functions.

## Risks
A permissive parser could silently treat the invalid token as zero or an external symbol, producing misleading profile data. Overly broad error recovery could also hide the actual bad field.

## Test/Build Signals
The expected signal is a parser failure or explicit diagnostic for a bad hexadecimal address. Successful binary rewriting would be the wrong signal for a test that expects malformed input rejection.
