# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_hooks.h

## Purpose
Defines the core testsuite support API and macros used across libstdc++ tests: assertion/abort behavior, resource-limit declarations, callback batching, copy/dtor instrumentation, conversion helpers, semaphore declarations, and locale-related utilities.

## Important APIs/data structures
- `VERIFY(...)`: central assertion macro printing file, line, pretty function, and expression before aborting.
- `THROW(X)`: compatibility macro mapping to dynamic exception specifications or `noexcept(false)` depending on language mode.
- Resource helpers: declarations for `set_memory_limits`, `set_file_limit`, `verify_demangle`.
- `func_callback`: fixed-capacity callback collector for up to 15 `void()` tests.
- Wrapper runners: `run_tests_wrapped_locale`, `run_tests_wrapped_env`.
- Instrumentation types: `object_counter`, `copy_constructor`, `assignment_operator`, `destructor`, `copy_tracker`.
- `conversion<Container>::iterator_to_const_iterator()`.
- Cross-process synchronization class `semaphore`.
- `test_tm(...)`.
- Feature macros like `ISO_8859(...)` and `CORRECT_THREAD_LOCAL_DTORS`.

## Control flow
- `VERIFY` evaluates its expression, prints a diagnostic, and aborts immediately on false.
- `func_callback::push_back` appends test function pointers for later execution by wrapper helpers.
- `copy_constructor`, `assignment_operator`, and `destructor` maintain static counters and can force exceptions on configured invocation counts.
- `copy_tracker` forwards lifetime/copy events into those static counters and can arrange for copy-triggered exception injection.
- `conversion::iterator_to_const_iterator` enforces implicit iterator-to-const-iterator conversions at compile time.

## Dependencies
- Internal libstdc++ headers: `<bits/c++config.h>`, `<bits/stdexcept_throw.h>`.
- Standard/POSIX pieces: `<ctime>`, `<stdio.h>`, optional `<sys/stat.h>`, optional `<unistd.h>`.

## Integration points
- This is one of the most widely shared headers in the testsuite; many other listed helpers include it directly.
- Its declarations are implemented by `testsuite_hooks.cc`.
- `VERIFY` establishes the common failure contract used by most tests and support headers.

## Risks
- `func_callback` has a fixed-size array and no bounds check in `push_back`, so callers must respect the 15-test limit.
- Process-global behavior in wrapper runners and semaphore support can be unsafe in parallelized harnesses if misused.
- Assertion failures abort the process immediately, which is useful for tests but harsh for libraries trying to recover.

## Test/build signals
- Configure-time macros control significant portions of behavior and platform support.
- The presence of both old exception-spec support and modern `noexcept` adaptation shows this header is designed to span many language modes.
- Any test using non-inline declarations from this header must link `testsuite_hooks.cc`.
