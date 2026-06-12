# Research: sources/libunwind/tests/ia64-test-rbs.h

## Purpose
Defines the synthetic stack/backing-store geometry shared by the IA-64 register backing store assembly test.

## Important APIs/Data Structures
- macros/constants: NSTACKS, STACK_SIZE_SHIFT, STACK_SIZE

## Control Flow
The file is declarative only: consumers include it to obtain sizing constants, and no runtime control flow originates here.

## Dependencies
- The file has minimal direct dependencies beyond the default compiler/toolchain for its language.

## Integration Points
- This header is only meaningful when included by its matching IA-64 assembly source; alone it does not drive a test.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.

## Test/Build Signals

