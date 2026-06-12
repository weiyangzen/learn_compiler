# Research: sources/gcc/libgcobol/posix/t/Makefile

## Purpose
This makefile builds and runs a small COBOL-based smoke-test suite for the POSIX UDF layer. Its stated goal is to ensure wrappers compile and execute without crashing.

## Important APIs/data structures
- Variables:
  - `COBC = gcobol`
  - `LDFLAGS = -L $$(pwd) -Wl,-rpath -Wl,$$(pwd)` to load local shared libraries during test execution.
  - `TESTS = errno exit localtime stat`
- Pattern rule `% : %.cbl` compiles each test with includes from the local directory plus `../cpy` and `../udf`.
- Dependency aliases:
  - `exit` depends on `../udf/posix-exit.cbl`
  - `errno` depends on `../udf/posix-mkdir.cbl`
  - `stat` and `localtime` depend on `../udf/posix-stat.cbl`
- `test` target runs every built executable in sequence.

## Control flow
Running `make` builds each named test executable from a same-named `.cbl` source using `gcobol`. Running `make test` echoes the test name and invokes each program. `clean` removes objects and built binaries derived from local `.cbl` files.

## Dependencies
- Requires the `gcobol` compiler and any runtime libraries discoverable through the local `-L` and `rpath` settings.
- Assumes corresponding COBOL test programs exist in the directory.
- Pulls in generated or handwritten UDF sources from `../udf` and copybooks from `../cpy`.

## Integration points
- Serves as the first execution-level validation for the POSIX shim and UDF generation pipeline.
- Exercises wrappers such as `posix_errno`, `posix_localtime`, and `posix_stat` indirectly through COBOL.

## Risks
- These are smoke tests, not exhaustive semantic tests; “does not crash” is a much weaker guarantee than correctness.
- The dependency mapping is slightly indirect, for example the `errno` test depending on `posix-mkdir.cbl`, which can confuse maintainers.
- Runtime linking depends on the local working directory and may behave differently under alternate build environments.

## Test/build signals
- Successful compilation confirms the UDFs, copybooks, and COBOL compiler are mutually compatible.
- Successful `make test` is an integration signal for the shim ABI and runtime loading path.
- Additional assertions inside the COBOL tests would be needed for stronger behavioral coverage.
