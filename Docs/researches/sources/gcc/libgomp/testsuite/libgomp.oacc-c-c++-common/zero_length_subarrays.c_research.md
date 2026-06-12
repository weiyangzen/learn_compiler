# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/zero_length_subarrays.c

## Purpose
Ensures zero-length OpenACC subarray clauses are accepted for both present-style and create/copy-style data clauses and do not cause runtime failures.

## Important APIs/Data Structures
Defines two helpers, `subzero_present` and `subzero`, each containing a series of `#pragma acc data` clauses over `a[0:n]`. `main` uses a fixed-size local array `a[n]` and calls the helpers with `n == 0`.

## Control Flow
`main` first creates a normal data region for `a`, calls `subzero_present(a, 0)` inside it, then calls `subzero(a, 0)` outside. The file performs no explicit computation; success is simply surviving these zero-length clauses.

## Dependencies
Depends on front-end parsing and runtime handling of zero-length array sections in OpenACC data clauses. There are no external headers or runtime APIs beyond the directives themselves.

## Integration Points
Targets edge handling in section-length normalization and data-region bookkeeping. It is especially relevant for compilers/runtimes that compute byte counts from user-provided section bounds.

## Risks
Because it only checks for absence of crashes or diagnostics, subtle incorrect bookkeeping may remain undetected if it does not manifest immediately. The test also does not inspect presence state afterward.

## Test/Build Signals
This is effectively a smoke test. Build success means the clauses parse, and run-time success means the process exits normally when zero-length sections are encountered.
