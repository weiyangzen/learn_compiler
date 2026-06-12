# Research: sources/linux/kernel/sysctl-test.c

## Purpose
`sysctl-test.c` is a KUnit suite for the proc sysctl integer handler, focused on `proc_dointvec()` behavior for null data, zero lengths, file-position handling, valid reads/writes, and integer overflow boundaries.

## Important APIs/data structures
- `KUNIT_PROC_READ` and `KUNIT_PROC_WRITE` mirror the direction argument passed to proc handlers.
- Each test builds a local `struct ctl_table` with `.proc_handler = proc_dointvec`.
- The suite uses `KUNIT_EXPECT_*` and `KUNIT_ASSERT_*` assertions.
- `sysctl_test_cases[]` lists ten test cases, and `sysctl_test_suite` registers them through `kunit_test_suites()`.

## Control flow
Each test creates a minimal `ctl_table`, allocates or prepares a user-like buffer, calls `proc_dointvec()`, and validates the return code, consumed length, file position, and stored data. Negative tests verify no data access or no mutation when inputs are invalid. Positive tests verify ASCII formatting and parsing for signed integers.

## Dependencies
The suite depends on KUnit and `linux/sysctl.h`. It directly tests handler behavior implemented in `sysctl.c`, especially `do_proc_dointvec()`, integer conversion, length handling, and min/max paths through `extra1`/`extra2`.

## Integration points
The suite is built as a kernel KUnit test module or built-in test depending on kernel test configuration. It gives focused regression coverage for proc sysctl handlers used across many kernel tunables.

## Risks
The buffers are cast to `__user` but allocated with KUnit helpers, matching common in-kernel test practice for these helpers. The local source contains a duplicated `.mode = 0644` initializer in one test table; duplicate designators in C are warnings or errors depending on compiler flags, so this is a build signal for this local tree.

## Test/build signals
The suite's own pass/fail output is the primary signal. It requires KUnit and relevant sysctl support. Boundary tests for values below `INT_MIN` and above `INT_MAX` should return `-EINVAL` and leave table data unchanged.
