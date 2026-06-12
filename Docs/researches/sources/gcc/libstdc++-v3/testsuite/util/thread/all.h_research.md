# Research: sources/gcc/libstdc++-v3/testsuite/util/thread/all.h

## Purpose
Provides a small thread-test utility that checks whether a C++ threading wrapper type has the same size and alignment characteristics as its native handle representation.

## Important APIs/data structures
- `__gnu_test::compare_type_to_native_type<_Tp>()`.

## Control flow
- Extracts `_Tp::native_handle_type`.
- Uses `std::conditional` to normalize the native-handle representation: `std::thread` uses the handle type directly, other wrappers are assumed to expose a pointer to the native object.
- Compares `sizeof` and `__alignof__` for `_Tp` versus the normalized native type.
- On mismatch, builds a diagnostic string and throws `std::runtime_error`.

## Dependencies
- `<sstream>`, `<stdexcept>`, `<type_traits>`, `<thread>`.

## Integration points
- Intended for C++11 thread-related tests checking ABI layout assumptions for `std::thread`, mutexes, or similar wrappers with native handles.

## Risks
- Assumes a specific relationship between wrapper type and `native_handle_type`, which may not hold for every threading type.
- Diagnostic text has a small bug: it prints `st` where alignment values should be reported, so mismatch messages may be slightly misleading.

## Test/build signals
- C++11-only by design.
- Runtime check rather than compile-time assertion, which makes it suitable for ABI validation tests that want readable failure messages.
