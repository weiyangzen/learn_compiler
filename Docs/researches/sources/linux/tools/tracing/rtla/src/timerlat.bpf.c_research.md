# Research: sources/linux/tools/tracing/rtla/src/timerlat.bpf.c

## Purpose
This BPF program collects timerlat samples in kernel context. It updates per-CPU histograms and summary maps for IRQ, thread, and user contexts, detects threshold crossings, signals userspace through a ring buffer, and optionally tail-calls a user-provided BPF action program.

## Important APIs/Data Structures
The file defines BPF maps `hist_irq`, `hist_thread`, `hist_user`, `summary_irq`, `summary_thread`, `summary_user`, `stop_tracing`, `signal_stop_tracing`, and `bpf_action`. Read-only config variables include `bucket_size`, `output_divisor`, `entries`, `irq_threshold`, `thread_threshold`, and `aa_only`. Main helpers are `map_get()`, `map_set()`, `map_increment()`, `update_main_hist()`, `update_summary()`, `set_stop_tracing()`, and tracepoint handler `handle_timerlat_sample()`.

## Control Flow
For each `osnoise:timerlat_sample`, the handler exits early if stop tracing is set, converts latency to output units and microseconds, computes the bucket, updates the relevant context's histogram and summary, and calls `set_stop_tracing()` when IRQ or thread/user thresholds are met. `set_stop_tracing()` suppresses later samples, emits a ring-buffer notification, and tail-calls slot 0 of `bpf_action` if present.

## Dependencies
It depends on BPF helper availability, `linux/bpf.h`, `bpf_tracing.h`, CO-RE field layout compatibility for `trace_event_raw_timerlat_sample`, and `timerlat_bpf.h` summary enum values.

## Integration Points
`Makefile` compiles this with clang BPF and generates `timerlat.skel.h`. `timerlat_bpf.c` loads the skeleton, configures rodata and map sizes, attaches the program, polls the ring buffer, and reads maps for reporting.

## Risks
Per-CPU map sizes depend on user-provided histogram entries; large entries can increase memory use. `update_main_hist()` ignores overflow for the main hist maps while summary overflow is tracked separately. Threshold values are in microseconds while the tracepoint field is handled in nanoseconds/output units, so conversion consistency is critical.

## Test/Build Signals
Build signals are successful clang `-target bpf` compilation and bpftool skeleton generation. Runtime signals include nonzero hist/summary map values, ring-buffer notification on threshold, and optional BPF action tail-call execution.
