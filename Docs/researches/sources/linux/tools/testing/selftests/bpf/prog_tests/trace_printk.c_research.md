# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/trace_printk.c

## Purpose
This file tests `bpf_trace_printk()` output, including mutable rodata format strings, UTF-8 text, invalid format handling, and trace-pipe visibility.

## Important APIs/data structures
The entry point is `serial_test_trace_printk()`. It uses the light skeleton `trace_printk.lskel.h`, BSS counters/return values for normal, UTF-8, and invalid-spec calls, and `read_trace_pipe_iter()` with `trace_pipe_cb()` to count matching trace lines.

## Control flow
The test opens the light skeleton, verifies and mutates the first byte of a rodata format string before load, loads and attaches the program, waits briefly for its tracepoint to trigger, detaches, and checks BSS run counters and helper return values. It then reads trace pipe output, counting lines containing `SEARCHMSG` and `SEARCHMSG_UTF8`, and compares those counts to BSS counters.

## Dependencies
Dependencies include tracefs trace pipe access, the light skeleton, `test_progs.h`, and BPF helper support for `bpf_trace_printk`.

## Integration points
The file integrates BPF-side printk helper behavior with userspace trace-pipe reading. It also checks that writable-before-load rodata changes are reflected in the loaded program.

## Risks
Trace pipe content can be affected by concurrent tracing noise, buffering, or insufficient permissions. The source contains UTF-8 string literals, so build and editor handling must preserve encoding. Timing is based on a brief sleep after attach.

## Test/build signals
Passing signals are positive run counters and helper returns for valid messages, negative return for invalid specifier, successful trace-pipe iteration, and found counts matching BSS counters.
