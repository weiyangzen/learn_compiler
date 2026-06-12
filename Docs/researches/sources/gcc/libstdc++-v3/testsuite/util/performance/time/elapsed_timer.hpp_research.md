# Research: sources/gcc/libstdc++-v3/testsuite/util/performance/time/elapsed_timer.hpp

## Purpose
Declares a minimal elapsed-time helper used by PBDS performance benchmarks.

## Important APIs/Data Structures
- `class elapsed_timer` exposes `elapsed_timer()`, `reset()`, and `operator double() const`.
- The only state is `clock_t m_start`, stored as a protected member.

## Control Flow
- The header itself contains no algorithmic logic beyond the API declaration.
- Consumers typically create a timer, run a workload, and rely on implicit conversion to `double` to fetch elapsed seconds.
- `reset()` allows reuse without reconstructing the object.

## Dependencies
- `<time.h>` for `clock_t`.
- `<iosfwd>` is included but unused within this header.

## Integration Points
- Included by `timing_test_base.hpp`, which treats `elapsed_timer` as the low-level measurement primitive.
- The protected `m_start` member allows subclassing, although no subclass is visible in the listed files.
- The API is intentionally tiny so benchmark code can stay generic and header-only.

## Risks
- The implicit conversion API is convenient but less explicit than a named `elapsed()` accessor.
- The unused `<iosfwd>` include suggests some drift from earlier revisions or planned stream support.
- The header does not document whether timing is CPU time or wall time; users must inspect the `.cc` file.

## Test/Build Signals
- Requires `elapsed_timer.cc` to provide the definitions.
- Consumers will fail at link time, not compile time, if the implementation object file is omitted.
- No standalone tests are embedded here; the timer is validated indirectly through the timing framework.
