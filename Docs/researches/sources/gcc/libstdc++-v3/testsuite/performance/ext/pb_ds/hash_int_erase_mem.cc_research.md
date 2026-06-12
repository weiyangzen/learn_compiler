# Research: sources/gcc/libstdc++-v3/testsuite/performance/ext/pb_ds/hash_int_erase_mem.cc

## Purpose
Drives a PBDS benchmark over native baselines and PBDS typelists using the XML performance formatter and shared test helpers.

## Important APIs/Data Structures
- `xml_test_performance_formatter` plus PBDS shared test helpers from `performance/...` headers.
- Native baseline container typedefs and PBDS typelist application through `__gnu_cxx::typelist::apply(...)`.

## Control Flow
- Creates fixed-size input data and an XML formatter for the benchmark session.
- Builds one PBDS test helper object and runs it against native baselines and PBDS typelists.
- Maps unexpected exceptions to a failing exit code instead of reporting partial results.

## Dependencies
- Direct includes: `<ext/typelist.h>`, `<testsuite_allocator.h>`, `<performance/io/xml_formatter.hpp>`, `<io/verified_cmd_line_input.hpp>`, `<testsuite_rng.h>`, `<common_type/assoc/common_type.hpp>`, `<performance/assoc/mem_usage/erase_test.hpp>`, `<iostream>`, `<vector>`, `<functional>`.
- Depends on PBDS support headers under `performance/`, `common_type/`, `native_type/`, and `io/` rather than only public standard-library headers.
- Uses allocator instrumentation from the testsuite to measure memory behavior.

## Integration Points
- Feeds results into the PBDS XML performance-reporting path instead of the simpler `report_performance` text output used by many non-PBDS tests.
- Provides native baseline container runs alongside PBDS typelists, which is the main comparison point for the benchmark family.

## Risks
- Randomized or pseudo-random data generation can make results less reproducible unless the surrounding harness fixes seeds or environmental state.
- Most concrete operations are hidden in shared helper templates, so this driver source alone does not fully expose the benchmark semantics.
- Catch-all exception handling suppresses detailed failure diagnostics and can hide which container/helper triggered the error.

## Test/Build Signals
- There are no file-local DejaGnu directives, so execution expectations mainly come from the surrounding testsuite harness.
- Success/failure is signaled through XML benchmark output on the normal path and `Test failed` plus `-1` on the exception path.
