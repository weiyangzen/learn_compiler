# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/ringbuf.c

## Purpose
This comprehensive harness validates libbpf and kernel ring buffer behavior: mmap permissions, polling/consuming, notification flags, batched consumption, using sample data as map keys, `bpf_ringbuf_write`, and overwrite mode accounting.

## Important APIs/data structures
- `struct sample` is the shared record layout with PID, sequence, value, and comm.
- Global `sample_cnt`, `skel`, `skel_map_key`, and `ringbuf` coordinate callbacks and subtests.
- Callback helpers include `process_sample()`, `process_n_sample()`, and `process_map_key_sample()`.
- Subtests: `ringbuf_subtest`, `ringbuf_n_subtest`, `ringbuf_map_key_subtest`, `ringbuf_write_subtest`, and `ringbuf_overwrite_mode_subtest`.
- Uses `ring_buffer__new/add/poll/consume/consume_n/ring`, `ring__consume`, and ring introspection APIs such as `ring__avail_data_size()`.

## Control flow
`ringbuf_subtest()` creates a one-page ring, validates writable/read-only mmap permissions and remap/protect failures, attaches the BPF program, triggers samples, checks kernel-reported ring positions/sizes, polls and consumes samples, and validates adaptive/no/forced wakeup behavior with a background polling thread. `ringbuf_n_subtest()` produces 32 samples and consumes them in groups of four. `ringbuf_map_key_subtest()` verifies a sample can be used as a key in a hash map. `ringbuf_write_subtest()` tests `bpf_ringbuf_write` after manipulating consumer position. `ringbuf_overwrite_mode_subtest()` verifies reservation failures, overwrite position, producer position, and available data in overwrite mode. `test_ringbuf()` dispatches all subtests.

## Dependencies
Requires generated lightweight skeletons for five ringbuf BPF programs, mmap/mremap/mprotect support, pthreads, epoll, syscall-triggered tracepoints, and kernel ring buffer map features including overwrite mode.

## Integration points
The test exercises both libbpf user-space ring APIs and BPF helper-side ring operations. BSS fields expose BPF-side counters and ring metadata for comparison with user-space `ring` introspection.

## Risks
Timing-sensitive notification checks use sleeps and `pthread_tryjoin_np()`. Mmap permission expectations are kernel ABI-sensitive. Global ringbuf/skel state must be cleaned up between subtests to avoid stale callbacks.

## Test/build signals
Pass requires each subtest's skeleton load/attach, expected mmap permission outcomes, correct sample values/counts, correct BPF counters (`dropped`, `total`, `discarded`, etc.), successful batched consumption, and overwrite accounting matching calculated positions.
