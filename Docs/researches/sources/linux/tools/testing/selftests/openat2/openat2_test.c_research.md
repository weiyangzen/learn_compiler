# Research: sources/linux/tools/testing/selftests/openat2/openat2_test.c

## Purpose
Validates the core `openat2(2)` ABI: structure sizing, zero-extension rules, alignment tolerance, flag validation, mode validation, resolve flag conflicts, and unknown-bit rejection.

## Important APIs/Data Structures
Defines `struct open_how_ext`, `struct struct_test`, `struct flag_test`, `NUM_OPENAT2_STRUCT_TESTS`, `NUM_OPENAT2_STRUCT_VARIATIONS`, and `NUM_OPENAT2_FLAG_TESTS`. Uses `raw_openat2()`, `sys_openat2()`, `fdreadlink()`, `fcntl()`, and kselftest result functions.

## Control Flow
`main()` sets a kselftest plan of all structure variations plus flag tests. `test_openat2_struct()` loops through valid and invalid structure sizes across several intentional misalignments. `test_openat2_flags()` opens either `.` or a temporary file path and checks success, negative errno, and returned file status flags.

## Dependencies
Depends on openat2 helper wrappers, Linux open flags, `/tmp` for creation cases, kselftest TAP output, and sanitizer-enabled builds from the Makefile.

## Integration Points
Exercises syscall ABI behavior directly and shares helper code with the path-resolution tests.

## Risks
Filesystem support can skip valid `O_TMPFILE` combinations with `-EOPNOTSUPP`. Architecture-specific `O_LARGEFILE` values are approximated in-source and noted as imperfect for some architectures.

## Test/Build Signals
The kselftest plan is `NUM_OPENAT2_STRUCT_VARIATIONS * NUM_OPENAT2_STRUCT_TESTS + NUM_OPENAT2_FLAG_TESTS`. Unsupported `openat2` produces skipped cases; mismatched returns or flags produce kselftest failures.
