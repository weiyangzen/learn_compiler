# Research: sources/gcc/libgomp/testsuite/libgomp.c/doacross-5.c

## Purpose
Exercises ordered-doacross synchronization with sink/source dependencies over one- and multi-dimensional loop nests, validating both legacy and newer spellings.

## Important APIs/Data Structures
The file uses shared arrays as observable iteration state so each ordered sink reads a value written by an earlier ordered source. Principal OpenMP constructs are parallel private (l); for schedule(static, 1) ordered (1) nowait; atomic write; ordered doacross(sink: omp_cur_iteration - 1); atomic read; atomic write; ... .

## Control Flow
A parallel region runs ordered loops in which each iteration writes a marker, waits on sink dependencies, validates predecessor state, and then publishes completion with a source dependency before later loops verify final arrays.

## Dependencies
There are no notable source includes or special `dg-*` requirements here; the test mainly depends on baseline libgomp/OpenMP runtime support and the compiler honoring the directives present in the file.

## Integration Points
The ordered-doacross tests cover both front-end clause parsing and runtime ordered scheduling, so they integrate compiler lowering with libgomp’s ordered-dependence bookkeeping.

## Risks
Ordered-dependence tests are dense and easy to misread; one indexing or schedule change can invalidate the expected predecessor relations and produce hard-to-debug failures.

## Test/Build Signals
Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
