# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_veristat.c

## Purpose
This test validates the `veristat` command-line tool's `-G` global-variable setting parser for scalar, enum, array, nested struct/union, file-based input, and error cases.

## Important APIs/data structures
`struct fixture` holds temporary output file path/fd, output buffer, and resolved `veristat` binary path. Macro `__CHECK_STR()` asserts that captured output contains an expected substring. Each subtest shells out to `veristat set_global_vars.bpf.o`.

## Control flow
Each subtest calls `init_fixture()`, runs a `SYS` or `SYS_FAIL` command with stdout or stderr redirected to the temp file, reads/preads captured output, checks expected text, and tears down. Success cases set many variables and nested fields. Failure cases cover out-of-range values, unsupported pointer arrays, array bounds, missing enum values, array index on non-array, and missing array index for arrays.

## Dependencies
Dependencies include a built `veristat` binary in the current or parent directory, `set_global_vars.bpf.o`, shell execution, temp files, and string matching helpers from `test_progs.h`.

## Integration points
This is a userspace tooling selftest rather than a kernel attach test; it integrates the BPF selftest harness with the veristat executable and BTF/global-variable parser behavior.

## Risks
The fixture does not abort if the binary is missing after printing failure, so later command strings can be invalid. Output substring checks are sensitive to diagnostic wording changes.

## Test/build signals
Pass requires command success/failure to match each case and captured output to contain all expected rendered values or error messages.
