# Research: sources/gcc/libstdc++-v3/libsupc++/eh_atomics.h

## Purpose
Defines small atomic reference-count helpers for exception objects. The code chooses built-in atomics when lock-free integers are available and falls back to libstdc++ atomicity helpers otherwise.

## Important APIs/Data Structures
Key exported or locally significant symbols are __eh_atomic_inc, __eh_atomic_dec. Visible dependencies include <bits/c++config.h>, <bits/atomic_word.h>, <bits/atomic_lockfree_defines.h>, <ext/atomicity.h>, with important configuration macros such as _EH_ATOMICS_H.

## Control Flow
Both inline helpers branch at compile time on lock-free integer support. The fast path uses built-in atomic add/sub fetch with acquire-release ordering; the fallback path routes through libstdc++ atomicity helpers and synchronization annotations.

## Dependencies
Direct includes are <bits/c++config.h>, <bits/atomic_word.h>, <bits/atomic_lockfree_defines.h>, <ext/atomicity.h>. Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
