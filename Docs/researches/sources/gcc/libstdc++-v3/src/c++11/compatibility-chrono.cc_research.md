# Research: sources/gcc/libstdc++-v3/src/c++11/compatibility-chrono.cc

## Purpose
Provides a compatibility definition of `std::chrono::system_clock` for older ABIs where the clock duration type and implementation differed from the modern build.

## Important APIs/data structures
- Reincludes `<chrono>` under renamed `system_clockXX` / `steady_clockXX` identifiers to avoid clashing with the current definitions.
- Defines a compatibility `chrono::system_clock` struct with nested `duration`, `rep`, `period`, `time_point`, and `is_steady`.
- Exports `system_clock::now()`.

## Control flow
- Rejects gnu-versioned-namespace builds where the compatibility layer is unnecessary.
- Chooses microsecond or second resolution for `system_clock::duration` depending on `_GLIBCXX_USE_GETTIMEOFDAY`.
- `now()` uses `gettimeofday` when available, otherwise `std::time(0)` plus `time_point_cast` to the compatibility duration.

## Dependencies
- `<bits/c++config.h>`, `<chrono>`, and optional `<sys/time.h>`.
- Guarded by `_GLIBCXX_USE_C99_STDINT_TR1`.

## Integration points
- Included in `cxx0x_compat_sources` from the parent `src/Makefile.am`.
- Exists to satisfy old binary expectations about chrono symbol names and clock behavior.

## Risks
- Compatibility durations differ by platform configuration, so binary expectations are tightly coupled to configure results.
- Precision and epoch conversion are only as strong as the available fallback path.

## Test/build signals
- Built with an explicit `-std=gnu++11` rule in `src/Makefile.am`.
- Validation is primarily ABI-focused: the old `system_clock` symbols must remain available and return plausible timestamps.
