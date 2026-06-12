# Research: sources/gcc/libstdc++-v3/src/c++11/compatibility-atomic-c++0x.cc

## Purpose
Supplies deprecated ABI-compatibility symbols for early `<atomic>` interfaces, mainly around `atomic_flag` operations and symbol-version aliases preserved for old shared-library consumers.

## Important APIs/data structures
- Anonymous `flag_table[1 << LOGSIZE]` provides address-hashed fallback spin flags.
- Compatibility class `std::__atomic0::atomic_flag` derives from `__atomic_flag_base`.
- Exported C wrappers: `atomic_flag_test_and_set_explicit`, `atomic_flag_clear_explicit`, `__atomic_flag_wait_explicit`, and `__atomic_flag_for_address`.
- GNU `asm(".symver ...")` aliases preserve older exported names when symbol versioning is enabled.

## Control flow
- When shared-library support is enabled, defines a mutex-backed fallback implementation of `test_and_set` and `clear`.
- Address hashing in `__atomic_flag_for_address` maps arbitrary storage locations to a bounded table of spin flags.
- `__atomic_flag_wait_explicit` busy-waits by repeatedly calling the compatibility `test_and_set`.
- Optional symbol-version directives remap newer internal names back onto legacy GLIBCXX versions.

## Dependencies
- `<atomic>` and `<mutex>`.
- Build- and platform-configuration macros gate threading, symbol versioning, and shared-library behavior.

## Integration points
- Added to `cxx0x_compat_sources` by `src/Makefile.am` when GNU inline namespaces are not used.
- Exists solely to preserve exported ABI for older binaries, not to implement the modern fast path.

## Risks
- Fallback waiting is a pure spin loop and intentionally weak compared with modern atomics.
- The symbol-version machinery is platform-specific and easy to break with mangling or macro changes.
- Address hashing can create contention because many addresses share the same small flag table.

## Test/build signals
- `src/Makefile.am` gives it an explicit `-std=gnu++11` compile rule.
- ABI validation matters more than unit behavior: old binaries expecting `GLIBCXX_3.4.11` atomic symbols must continue linking and running.
