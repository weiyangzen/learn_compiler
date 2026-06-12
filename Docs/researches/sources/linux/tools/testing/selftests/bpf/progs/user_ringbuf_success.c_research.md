# Research: sources/linux/tools/testing/selftests/bpf/progs/user_ringbuf_success.c

## Purpose
This positive test validates successful user ring buffer draining and kernel ring buffer publishing, including a small bidirectional protocol and epoll-oriented no-op drain behavior.

## Important APIs and Data Structures
Maps `user_ringbuf` and `kernel_ringbuf` carry user-to-kernel and kernel-to-user messages. Globals `pid`, `err`, `val`, `read`, `kern_mutated`, `user_mutated`, and `expected_user_mutated` expose state. Message definitions come from `test_user_ringbuf.h`. Helpers include `bpf_user_ringbuf_drain`, `bpf_dynptr_data`, `bpf_dynptr_read`, `bpf_ringbuf_reserve`, `bpf_ringbuf_submit`, `bpf_ringbuf_discard`, `bpf_loop`, and `bpf_get_current_pid_tgid`.

## Control Flow
`test_user_ringbuf_protocol` drains user messages for the configured process, validates and mutates payloads, and publishes kernel responses through the kernel ring buffer. `test_user_ringbuf` performs a simpler drain/read path. `test_user_ringbuf_epoll` drains with a do-nothing callback to support readiness tests.

## Dependencies
The file depends on user ring buffer and kernel ring buffer map types, dynptr helpers, loop helper support, and syscall fentry attachment through `SYS_PREFIX`.

## Integration Points
Userspace writes protocol messages into the user ring buffer, triggers the syscall hooks, reads globals, and consumes kernel ringbuf messages.

## Risks
Protocol expectations are split between this BPF program and `test_user_ringbuf.h`/userspace. Mismatched message sizes or pid filtering can cause apparent drain failures.

## Test/Build Signals
Expected signals are zero `err`, incremented `read`, matching mutation counters, and kernel ringbuf messages published in the expected order.
