# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_io.h

## Purpose
Provides instrumented stream buffer and locale facet test doubles for iostream tests. These helpers let tests inspect protected streambuf state, detect synchronization, and inject failures from streambuf or facet virtual calls.

## Important APIs/data structures
- `constraint_buf<T>` and typedefs such as `constraint_streambuf`, `constraint_filebuf`, `constraint_stringbuf`.
- `sync_buf<T>` and typedefs such as `sync_streambuf`.
- Exception marker types: `underflow_error`, `overflow_error`, `positioning_error`, `facet_error`.
- `fail_buf<T>` and typedefs such as `fail_streambuf`.
- `fail_num_get<T>` / `fail_num_put<T>` plus char/wchar typedefs.

## Control flow
- `constraint_buf` exposes helper predicates like `write_position`, `read_position`, `unbuffered`, and `check_pointers` that query protected pointer members inherited from a streambuf base.
- `sync_buf::sync()` sets a flag so tests can see whether sentry creation or explicit flush logic invoked `pubsync()`.
- `fail_buf` initializes a tiny get area and then throws distinct exceptions from `underflow`, `uflow`, `overflow`, `seekoff`, `seekpos`, and `sync`.
- `fail_num_get` and `fail_num_put` override all virtual parsing/formatting hooks to throw `facet_error` immediately, allowing tests to verify exception propagation and sentry behavior.

## Dependencies
- `<ios>` and the standard iostream locale classes/types it brings in.

## Integration points
- Used by streambuf, filebuf, stringbuf, formatted I/O, and locale facet tests.
- Works by subclassing standard library implementation types so tests can access and validate otherwise protected internal state.

## Risks
- Closely tied to standard streambuf protected-member conventions; if implementation internals shift, these checks may need adjustment.
- Throwing from low-level stream/facet hooks can trigger implementation-defined cleanup paths, so tests must be written carefully.
- Wide-character typedefs depend on `_GLIBCXX_USE_WCHAR_T`.

## Test/build signals
- Header-only runtime helpers.
- Multiple failure-injection classes indicate the testsuite heavily exercises exception safety and sentry/flush behavior in the iostream subsystem.
