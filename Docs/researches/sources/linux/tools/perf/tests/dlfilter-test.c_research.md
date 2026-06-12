# Research: sources/linux/tools/perf/tests/dlfilter-test.c

## Purpose
This test verifies the perf dlfilter C API by synthesizing a perf.data stream, compiling a small test program, and running `perf script` with dlfilter shared objects.

## Important APIs and Data Structures
`test_data` carries perf paths, generated file names, symbol addresses, filter metadata, and a `perf_tool`. Writers synthesize attr, comm, mmap, and sample records. Helpers find dlfilter paths, filter descriptions, program symbols, and execute commands.

## Control flow
`test__dlfilter` tests API version 0 and 2. Each version locates the filter, validates description text, requires gcc, writes and compiles a C program, finds `foo` and `bar` symbols, creates a pipe-format perf.data file with one sample, optionally dumps it, then runs `perf script --dlfilter` three times with different early-filter arguments.

## Dependencies
It depends on gcc, executable perf path discovery, dlfilter shared objects, perf synthetic event APIs, DSO/map/symbol APIs, temporary files under `/tmp`, and shell command execution.

## Integration points
Registered as `DEFINE_SUITE("dlfilter C API", dlfilter)`. It invokes the built perf binary externally and uses dlfilters from the perf installation or exec path.

## Risks
External command execution, compiler availability, symbol lookup, and filesystem cleanup are environmental. Verbosity controls whether generated files are retained. The test skips when filters or gcc are absent.

## Test and Build Signals
Runtime signal is `perf test "dlfilter C API"` returning `Ok` for versions 0 and 2 or `Skip` for missing prerequisites.
