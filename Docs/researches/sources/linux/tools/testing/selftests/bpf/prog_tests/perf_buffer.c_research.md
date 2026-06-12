# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/perf_buffer.c

## Purpose
This selftest validates libbpf perf buffer consumption across online CPUs. It loads `test_perf_buffer`, filters events to the current PID, triggers the kprobe on each online CPU, and verifies that the perf buffer reports CPU-local sample data and exposes per-buffer file descriptors/consume APIs correctly.

## Important APIs/data structures
- `serial_test_perf_buffer()` is the entry point and is serialized because it changes thread CPU affinity and relies on global perf-buffer delivery.
- `on_sample()` is the perf buffer callback; it reads the integer payload, compares it to the callback CPU, and records the CPU in a `cpu_set_t`.
- `trigger_on_cpu()` uses `pthread_setaffinity_np()` and `usleep(1)` to force a probe trigger on a selected CPU.
- Uses `test_perf_buffer.skel.h`, `perf_buffer__new()`, `perf_buffer__poll()`, `perf_buffer__consume_buffer()`, `perf_buffer__buffer_cnt()`, `perf_buffer__buffer_fd()`, and `perf_buffer__epoll_fd()`.
- Uses `parse_cpu_mask_file()` and `libbpf_num_possible_cpus()` to distinguish possible CPUs from online CPUs.

## Control flow
The test reads the online CPU mask, loads/attaches the skeleton, stores `getpid()` in `my_pid_map`, creates a perf buffer, and checks that an epoll fd exists. It then iterates all possible CPUs, skips offline CPUs, pins the current thread to each online CPU, and triggers the BPF program. A poll should invoke callbacks for every online CPU. The second phase iterates the individual perf-buffer rings, drains each ring, triggers that CPU again, consumes that specific buffer, and verifies the callback observed the CPU.

## Dependencies
This depends on the generated `test_perf_buffer` skeleton, kernel perf-event/perf-buffer support, CPU affinity syscalls, `/sys/devices/system/cpu/online`, and test harness macros from `test_progs.h`. The callback is marked `no_sanitize_address` because the perf buffer sample data is mmap-backed memory that can confuse AddressSanitizer.

## Integration points
The BPF-side program must populate `perf_buf_map` and `my_pid_map`, and the sample payload is expected to be an `int` equal to the CPU number. The test integrates with libbpf's perf buffer API and the selftest harness through `serial_test_` naming and `ASSERT_*`/`CHECK` macros.

## Risks
The test is sensitive to CPU hotplug state, CPU affinity permissions, and timing of perf-buffer polling. It assumes each online CPU can run the current thread after affinity changes. Failure cleanup jumps sometimes bypass `out_free_pb`, so future edits should keep perf-buffer lifetime clear.

## Test/build signals
Pass signals include successful skeleton open/load/attach, no negative perf-buffer poll/consume results, `CPU_COUNT(cpu_seen) == nr_on_cpus`, and one unique buffer fd per online CPU. Build requires the generated skeleton and libbpf internal helper declarations to be available.
