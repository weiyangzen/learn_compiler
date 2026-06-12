# Research: sources/linux/tools/testing/selftests/bpf/bpftool_helpers.c

## Purpose
Provides helper functions for invoking `bpftool` from BPF selftests.

## Important APIs/data structures
Implements `run_bpftool_command(args)` and `get_bpftool_command_output(args, output_buf, output_max_len)`. Internal state caches the detected bpftool path.

## Control flow
`detect_bpftool_path()` checks `BPFTOOL`, then `./tools/sbin/bpftool`, then `../tools/sbin/bpftool`. `run_command()` builds a command string, runs it with `popen`, optionally reads stdout into a caller buffer, and returns `pclose()` status.

## Dependencies
Uses `bpf_util.h` for `strscpy`, libc process/file APIs, `PATH_MAX`, and `bpftool_helpers.h`.

## Integration points
Test code can call these wrappers instead of duplicating bpftool path discovery.

## Risks
Command arguments are concatenated into a shell command, so callers must provide trusted strings. Output reads do not explicitly nul-terminate the buffer. Path detection depends on test execution layout.

## Test/build signals
Success is a zero return from command wrappers and expected captured output when an output buffer is supplied.
