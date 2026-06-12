# Research: sources/linux/tools/testing/selftests/bpf/progs/trace_printk.c

## Purpose
This selftest program validates `bpf_trace_printk` formatting behavior, including normal formatting, invalid format specifiers, and UTF-8 format strings.

## Important APIs and Data Structures
Globals `trace_printk_ret`, `trace_printk_ran`, `trace_printk_invalid_spec_ret`, `trace_printk_utf8_ret`, and `trace_printk_utf8_ran` expose results. Static format strings include a UTF-8 string and an invalid specifier string. The main helper is `bpf_trace_printk`.

## Control Flow
The tracing entry point calls `bpf_trace_printk` with several format strings and records helper return values. It marks whether the normal and UTF-8 cases ran.

## Dependencies
The file relies on `vmlinux.h`, BPF helper headers, tracing macros, and `bpf_misc.h` for syscall prefix handling.

## Integration Points
It attaches to a syscall fentry hook selected by `SYS_PREFIX`. Userspace triggers the syscall and reads globals to check helper return values.

## Risks
Trace printk support and accepted format validation can vary with kernel changes. Non-ASCII format handling is intentional, so careless conversion to ASCII would weaken the test.

## Test/Build Signals
Successful build and attach plus nonzero run flags are expected. Return globals distinguish accepted normal/UTF-8 formats from invalid-spec behavior.
