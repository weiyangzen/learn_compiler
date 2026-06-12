# Research: sources/linux/lib/errseq.c

## Purpose

`errseq.c` provides a compact lockless sequence/error value that lets many consumers detect whether an error has occurred since their last sample.

## Important APIs and Data Structures

- `errseq_t` is a 32-bit value split into errno bits, a seen flag, and a counter.
- `ERRSEQ_SHIFT`, `ERRSEQ_SEEN`, `ERRNO_MASK`, and `ERRSEQ_CTR_INC` define the bit layout.
- `errseq_set()` records a negative errno and conditionally advances the counter.
- `errseq_sample()` initializes a consumer sample.
- `errseq_check()` tests for change without advancing.
- `errseq_check_and_advance()` reports and marks the current value as seen.

## Control Flow

Writers validate that the error is nonzero and within `MAX_ERRNO`, then loop with `cmpxchg()` to install the new errno. If the previous value had been seen, the counter advances; otherwise repeated errors can overwrite the stored error without consuming counter space. Sampling returns zero if the current error is still unseen so new subscribers will observe it. Check-only reads compare the current value to the caller's sample. Check-and-advance sets the seen bit, stores the advanced sample, and returns the encoded negative errno.

## Dependencies

The implementation uses atomic compare-exchange, `READ_ONCE()`, warning helpers, errno bounds, and log2-derived bit sizing from `MAX_ERRNO`.

## Integration Points

Filesystems and other shared state holders can store one `errseq_t` and give each observer its own sampled value. The API is safe from many contexts because it avoids locks for the shared sequence, though callers must serialize their own sample variable if shared.

## Risks

The counter has limited bits, so extremely frequent recorded errors can collide with old samples. `errseq_set()` rejects zero and out-of-range errors. `errseq_check_and_advance()` does not protect concurrent access to the caller's `since` variable. The last stored errno overwrites earlier unseen errors.

## Test and Build Signals

Tests should cover initial zero state, invalid error rejection, unseen sample behavior, seen-bit setting, repeated writes before and after sampling, concurrent writer races around `cmpxchg()`, and returned errno values from check-only versus check-and-advance paths.
