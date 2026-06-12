# Research: sources/linux/include/linux/errseq.h

## Purpose
Declares the errseq API used to record and sample writeback-style errors without losing whether a caller has already observed them.

## Important APIs/Data Structures
`errseq_t` is a `u32`. APIs are `errseq_set()`, `errseq_sample()`, `errseq_check()`, and `errseq_check_and_advance()`.

## Control Flow
A shared error sequence is updated with `errseq_set()`. Consumers take a snapshot with `errseq_sample()`, later check whether a new error occurred with `errseq_check()`, and can atomically advance their snapshot using `errseq_check_and_advance()`.

## Dependencies
Relies on base integer types; implementation is in `lib/errseq.c`.

## Integration Points
Used by filesystems and writeback paths to report asynchronous errors to file descriptors and sync/fsync callers.

## Risks
Callers must preserve their sampled value per observer. Treating `errseq_t` as a plain errno loses sequencing semantics.

## Test/Build Signals
Signals include errseq unit tests, writeback error propagation through fsync/syncfs, and concurrent set/check race coverage.
