# Research: sources/gcc/libstdc++-v3/src/c++11/compatibility-condvar.cc

## Purpose
Preserves compatibility for older `condition_variable` ABI surfaces, including the legacy `condition_variable_any` type and a nothrow wrapper for the old `condition_variable::wait` symbol.

## Important APIs/data structures
- Defines a minimal legacy `std::condition_variable_any` containing a `condition_variable` and `mutex`.
- Under GNU symbol versioning, defines `__gnu_cxx::__nothrow_wait_cv` and a `cracker` template to obtain a pointer-to-private-member for `std::condition_variable::_M_cond`.
- Uses a `.symver` alias to publish the wrapper as the old `GLIBCXX_3.4.11` symbol.

## Control flow
- Enforces C++11 compilation and disables itself for gnu-versioned-namespace builds.
- Provides defaulted constructor/destructor definitions for the old `condition_variable_any`.
- When the old `wait` ABI is needed, reaches into the base `__condvar` member and calls its low-level `wait(*lock.mutex())` directly.

## Dependencies
- `<condition_variable>` and thread support macros.
- GNU symbol-versioning support is required for the nothrow wrapper path.

## Integration points
- Added by `src/Makefile.am` to the main libstdc++ compatibility object set.
- Couples directly to the internal layout of `std::condition_variable`, making it a fragile ABI bridge.

## Risks
- The private-member access trick is intentionally invasive; layout changes in `condition_variable` would break this bridge.
- The wrapper exists for ABI preservation, not ideal semantics, so maintenance must prioritize symbol continuity over elegance.

## Test/build signals
- Explicitly compiled as C++11 in `src/Makefile.am`.
- ABI tests around legacy `condition_variable_any` and old `wait` symbol versions are the key validation signals.
