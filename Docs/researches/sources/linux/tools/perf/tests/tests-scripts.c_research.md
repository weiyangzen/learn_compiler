# Research: sources/linux/tools/perf/tests/tests-scripts.c

## Purpose
Runtime discovery and wrapping layer that turns executable shell scripts under tests/shell into perf test suites. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `dirent.h`, `errno.h`, `fcntl.h`, `linux/ctype.h`, `linux/kernel.h`, `linux/string.h`, `linux/zalloc.h`, `string.h`, `stdlib.h`, `sys/types.h`, `unistd.h`, `subcmd/exec-cmd.h`, `subcmd/parse-options.h`, `sys/wait.h`, `sys/stat.h`, `api/io.h`.
- Structs or struct declarations used here include `test_suite`.
- Main helper/test functions include `shell_tests__dir_fd`, `is_shell_script`, `is_test_script`, `shell_test__run`, `append_script`, `append_scripts_in_dir`.
- Perf/test framework APIs touched include `TEST_FAIL`, `TEST_SKIP`, `TEST_OK`, `openat`, `system`.

## Control flow
- Searches development, build, executable-relative, and installed shell-test directories; extracts each script description; allocates `test_suite`/`test_case` wrappers; and runs scripts with `system()`, mapping exit status `2` to `TEST_SKIP`.

## Dependencies
- local perf util/test headers and the system headers listed above; symbol resolution inputs such as kallsyms, vmlinux, or build-id data; executable shell scripts and standard shell environment.

## Integration points
- Bridges C test discovery to the shell scripts under `tools/perf/tests/shell`, preserving script descriptions and exclusive-test flags.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities; allocation and cleanup paths must stay paired to avoid leaks in repeated test runs; script discovery and command execution depend on path layout, executable bits, and shell quoting.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available; shell script exit `2` is converted to skip, while other non-zero exits become test failures.
