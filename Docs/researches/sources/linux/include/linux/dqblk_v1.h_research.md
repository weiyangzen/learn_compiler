# Research: sources/linux/include/linux/dqblk_v1.h

## Purpose
This header defines update block accounting constants for the old v1 quota format.

## Important APIs/data structures
- `V1_INIT_ALLOC`, `V1_INIT_REWRITE`, `V1_DEL_ALLOC`, and `V1_DEL_REWRITE` document the number of blocks needed for quota entry creation and deletion updates.

## Control flow
Quota code uses these constants when reserving or estimating file changes for v1 quota operations. The header does not define functions or runtime state.

## Dependencies
There are no include dependencies beyond the guard.

## Integration points
It integrates with quota format selection and reservation logic for old quota files.

## Risks
The constants are format assumptions; incorrect use can under-reserve quota metadata updates. Since no type system enforces which format is active, callers must pair these constants only with v1 code.

## Test/build signals
Build signals are limited to users including the header. Runtime validation is quota update success for v1 quota files without metadata reservation failures.
