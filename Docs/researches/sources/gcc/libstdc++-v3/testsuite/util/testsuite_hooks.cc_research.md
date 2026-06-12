# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_hooks.cc

## Purpose
Implements the non-inline runtime support declared by `testsuite_hooks.h`: memory/file limit helpers, demangling verification, locale/environment test wrappers, copy/destructor counters, System V semaphore support, and a canned `std::tm` builder.

## Important APIs/data structures
- `set_memory_limits(float)` and `set_file_limit(unsigned long)`.
- `verify_demangle(const char*, const char*)`.
- `run_tests_wrapped_locale(const char*, const func_callback&)`.
- `run_tests_wrapped_env(const char*, const char*, const func_callback&)`.
- Static state definitions for `object_counter`, `copy_constructor`, `assignment_operator`, `destructor`, `copy_tracker`.
- `semaphore` methods: constructor, destructor, `signal()`, `wait()`.
- `test_tm(...)`.

## Control flow
- Resource-limit helpers use `getrlimit`/`setrlimit` when `_GLIBCXX_RES_LIMITS` is enabled, with target-specific special cases for Linux x86_64 and HP-UX.
- `verify_demangle` calls `abi::__cxa_demangle`, translates status codes to human-readable strings on failure, and throws if the result does not match the expected name.
- Locale/env wrappers set global locale or environment state, run each callback stored in `func_callback`, and verify or restore process state afterwards.
- Semaphore construction either creates and initializes a SysV semaphore set or exits successfully when semaphores are unavailable so tests appear unsupported rather than failed.
- `signal()` and `wait()` are thin wrappers over `semop`.
- `test_tm` fills a static `std::tm` and returns it by value.

## Dependencies
- Local header `<testsuite_hooks.h>`.
- Optional POSIX headers for rlimits and SysV semaphores.
- Standard headers: `<list>`, `<string>`, `<stdexcept>`, `<clocale>`, `<cstdlib>`, `<locale>`, `<cxxabi.h>`.

## Integration points
- Linked into many tests that include `testsuite_hooks.h` and rely on out-of-line definitions.
- `testsuite_containers.h` depends indirectly on the same utility object file for some cross-standard checks via `testsuite_shared.cc`.
- Locale and environment wrappers support tests that need controlled process-global state around multiple test functions.

## Risks
- Global locale/environment mutation is process-wide and can interact badly with concurrent tests.
- The semaphore fallback exits the process, which is convenient for unsupported hosts but surprising if reused outside the testsuite.
- `test_tm` uses a static local `std::tm`; although returned by value, intermediate mutation is not thread-safe.

## Test/build signals
- Build behavior depends heavily on configure-time macros such as `_GLIBCXX_RES_LIMITS` and semaphore availability macros.
- This file must be linked whenever headers reference the declared out-of-line facilities.
- It mixes host-specific runtime probing with assertions/throws, so failures can indicate platform setup as much as library regressions.
