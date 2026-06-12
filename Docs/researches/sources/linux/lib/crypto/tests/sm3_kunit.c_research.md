# Research: sources/linux/lib/crypto/tests/sm3_kunit.c

## Purpose
This file instantiates KUnit tests and the generic benchmark for the SM3 hash implementation. It is a thin macro wrapper around `hash-test-template.h` plus the generated SM3 vectors.

## Important APIs/Data Structures
Template macros bind `HASH` to `sm3`, `HASH_CTX` to `sm3_ctx`, `HASH_SIZE` to `SM3_DIGEST_SIZE`, and the incremental functions to `sm3_init()`, `sm3_update()`, and `sm3_final()`. `sm3_test_cases[]` contains `HASH_KUNIT_CASES`, `benchmark_hash`, and the terminating empty entry.

## Control Flow
The shared template expands into setup/teardown, vector tests, randomized or consolidated checks, and the benchmark. Runtime control is KUnit invoking the `sm3` suite with `hash_suite_init` and `hash_suite_exit`.

## Dependencies
The file depends on `<crypto/sm3.h>`, `sm3-testvecs.h`, `hash-test-template.h`, KUnit suite macros, and module metadata declarations.

## Integration Points
The suite name is `sm3`, registered by `kunit_test_suite(sm3_test_suite)`. It exercises the public SM3 library API selected by the template macros.

## Risks
There is no SM3-specific local edge-case logic; all correctness coverage depends on the generated vector set and common template. Macro mistakes would affect every generated case.

## Test/Build Signals
Build failures indicate API or template signature mismatch. Runtime KUnit failures signal SM3 output mismatch or template harness problems; benchmark behavior depends on the common benchmark's configuration gates.
