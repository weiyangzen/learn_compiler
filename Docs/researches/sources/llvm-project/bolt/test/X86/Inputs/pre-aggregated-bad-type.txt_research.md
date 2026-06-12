# Research: sources/llvm-project/bolt/test/X86/Inputs/pre-aggregated-bad-type.txt

## Purpose
This text fixture is a negative test for unknown pre-aggregated profile record types. It contains a line beginning with `Z`, which is not one of the supported profile record tags used by the surrounding fixtures.

## Important APIs/Data Structures
The single record is `Z 100 200 1 0`. The data structure under test is the tagged profile-line format, where known tags such as `S`, `B`, `F`, and `E` have specific meanings.

## Control Flow
There is no runtime control flow. The profile reader should read the first token, fail to map `Z` to a known record kind, and emit a format error without trying to consume it as a valid branch.

## Dependencies
The file depends only on BOLT's pre-aggregated profile parser. Any binary used by the test is incidental because parsing should fail before symbol matching matters.

## Integration Points
This input integrates with parser validation and diagnostics. It protects the contract that profile files must use explicit supported tags rather than accepting arbitrary records.

## Risks
If unknown records are ignored, corrupted profile files may pass tests while losing important data. If they are misclassified, later stages may attach nonsensical counts to functions or branches.

## Test/Build Signals
The expected signal is a deterministic malformed-record diagnostic for record type `Z`. No rewritten output is expected from this negative fixture.
