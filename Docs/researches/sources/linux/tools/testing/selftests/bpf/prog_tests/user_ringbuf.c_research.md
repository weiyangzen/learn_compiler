# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/user_ringbuf.c

## Purpose
Exercises libbpf user ring buffer behavior and kernel consumption paths, including mmap protections, malformed samples, normal sample delivery, discard handling, batching, bidirectional message protocol, and blocking reserve wakeups.

## Important APIs/Data Structures
Uses `user_ringbuf_success` and `user_ringbuf_fail` skeletons, `struct user_ring_buffer`, `struct ring_buffer`, `struct sample`, `struct test_msg`, and globals `c_ringbuf_size`/`c_max_entries`. Key APIs are `user_ring_buffer__reserve`, `user_ring_buffer__submit`, `user_ring_buffer__discard`, `user_ring_buffer__reserve_blocking`, `ring_buffer__consume`, `bpf_map__set_max_entries`, `mmap`, `mprotect`, `mremap`, and raw syscalls used to trigger attached BPF programs.

## Control Flow
`test_user_ringbuf()` computes ring sizing, runs each `success_tests` subtest, then runs generated failure skeleton tests. Helpers open/load skeletons, set map sizes, create user and kernel ring buffers, attach BPF, write samples, manually corrupt producer metadata, and trigger kernel drains through syscalls.

## Dependencies
Depends on `test_progs.h`, Linux ring buffer and mmap UAPI headers, pthreads, `user_ringbuf_success.skel.h`, `user_ringbuf_fail.skel.h`, and shared message definitions in `../progs/test_user_ringbuf.h`.

## Integration Points
Integrates libbpf user-ringbuf APIs with BPF ring buffer maps, BPF skeleton BSS counters, kernel-side ringbuf consumption, and selftest subtest registration through `test__start_subtest` and `RUN_TESTS`.

## Risks
The tests are sensitive to page size, exact ring-buffer header layout, mmap permission semantics, errno values, async scheduling for blocking reserve, and syscall triggers matching the BPF program filters. Manual producer-position writes are intentionally brittle because they validate kernel rejection paths.

## Test/Build Signals
Passing signals include successful skeleton load/attach, expected mmap protection failures, exact BSS read/error counters, correct kernel/user message mutations, successful polling wakeup, and failure skeletons rejecting invalid programs.
