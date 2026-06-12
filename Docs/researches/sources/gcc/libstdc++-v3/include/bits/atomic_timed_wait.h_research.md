# Research: sources/gcc/libstdc++-v3/include/bits/atomic_timed_wait.h

## Purpose
This header layers timed waiting behavior on top of the untimed waiting primitives from `atomic_wait.h`. It converts caller-supplied clocks and relative durations into the wait clock used by the internal wait engine and exposes timed variants of address-based wait helpers.

## Important APIs/data structures
- `namespace __detail`
  - `using __wait_clock_t = chrono::steady_clock;`
  - `__to_wait_clock(...)` overloads convert arbitrary `time_point`s into the steady-clock domain used by the wait implementation.
  - `__wait_until_impl(const void*, __wait_args_base&, const chrono::nanoseconds&)` is the low-level timed wait declaration.
  - `__wait_until(...)` and `__wait_for(...)` are generic wrappers returning `__wait_result_type`.
- Public internal wait helpers:
  - `__atomic_wait_address_until(...)`
  - `__atomic_wait_address_until_v(...)`
  - `__atomic_wait_address_for(...)`
  - `__atomic_wait_address_for_v(...)`
  - These exist in predicate/value-function and direct-value forms, mirroring the untimed variants from `atomic_wait.h`.

## Control flow
- Absolute-time waits:
  - Convert the caller's deadline into `__wait_clock_t`.
  - Call `__wait_until_impl`.
  - If the caller's clock is not the wait clock and the internal wait reports timeout, re-check the caller clock before deciding whether the timeout is real.
- Relative-time waits:
  - Zero-duration waits do not block; they enable spinning flags and call the untimed wait implementation for a brief polling-only path.
  - Non-zero durations are rounded up into `steady_clock` duration and forwarded as an absolute deadline.
- Higher-level address waits:
  - Initialize `__wait_args`.
  - Load the initial observed value with `_M_setup_wait`.
  - Loop until the predicate is satisfied or a timed wait returns `_M_timeout`.
  - On wake, refresh state using `_M_on_wake`.

## Dependencies
- Directly depends on `<bits/atomic_wait.h>`.
- When atomic wait support is enabled, also includes `<bits/this_thread_sleep.h>` and `<bits/chrono.h>`.
- On Linux futex targets it includes `<sys/time.h>`, signaling that some timed wait backends use system time interfaces.

## Integration points
- Strict extension of `atomic_wait.h`; it reuses `__wait_args`, `__wait_result_type`, `__wait_impl`, and equality helpers rather than defining a separate timed wait system.
- Intended to support public and internal atomic wait APIs that need `wait_for` / `wait_until` semantics once C++20 atomic waiting is available.
- Its clock-conversion layer isolates higher-level code from backend wait-clock details.

## Risks
- Cross-clock timeout reporting is subtle; the extra timeout re-check for non-steady clocks exists specifically because the internal wait clock can disagree with the caller's clock.
- Relative zero-time waits intentionally degrade into spin-only behavior, so callers expecting an immediate but blocking timeout path will instead get bounded polling.
- The comments indicate future ABI/version growth for timeout encoding, which means this interface is already carrying forward-compatibility concerns.

## Test/build signals
- Entire header behavior is gated by `__glibcxx_atomic_wait`.
- Timed waiting correctness depends on `chrono::ceil`, `steady_clock`, and `time_point` conversions compiling cleanly.
- Comments explicitly note future C++26 behavior changes where waits will also return the last observed value, making this file a standards-evolution touchpoint.
- No embedded tests are present; successful timed instantiation across clock types is the main build signal visible here.
