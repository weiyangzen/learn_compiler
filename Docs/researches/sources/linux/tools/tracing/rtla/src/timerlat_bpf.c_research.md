# Research: sources/linux/tools/tracing/rtla/src/timerlat_bpf.c

## Purpose
This file is the userspace libbpf bridge for RTLA timerlat's BPF collector. When `HAVE_BPF_SKEL` is enabled, it opens and configures the generated skeleton, attaches the BPF program, polls stop notifications, reads histogram/summary maps, and loads optional BPF action programs.

## Important APIs/Data Structures
Static state includes `struct timerlat_bpf *bpf`, optional action `struct bpf_object *obj`, and `struct bpf_program *prog`. Public APIs are `timerlat_bpf_init()`, `timerlat_bpf_attach()`, `timerlat_bpf_detach()`, `timerlat_bpf_destroy()`, `timerlat_bpf_wait()`, `timerlat_bpf_restart_tracing()`, `timerlat_bpf_get_hist_value()`, `timerlat_bpf_get_summary_value()`, and `timerlat_load_bpf_action_program()`.

## Control Flow
`timerlat_bpf_init()` opens the skeleton, writes rodata options, resizes or disables histogram maps, optionally disables summaries for AA-only mode, and loads/verifies the object. Attach/detach wrap skeleton operations. `timerlat_bpf_wait()` creates a ring buffer on `signal_stop_tracing` and polls for threshold notifications. Restart writes zero to the `stop_tracing` map. Map getters read per-CPU arrays for IRQ/thread/user maps. Action loading opens a user BPF object, loads it, finds `action_handler`, and registers its fd in the `bpf_action` prog array.

## Dependencies
It is compiled only with `HAVE_BPF_SKEL`. It depends on generated `timerlat.skel.h`, libbpf APIs, RTLA `timerlat_params`, global `nr_cpus`, and matching map/program names from `timerlat.bpf.c`.

## Integration Points
`timerlat.c` calls this layer during timerlat config, enablement, wait/restart, reporting, and cleanup. Timerlat top/hist implementations query BPF maps through this API when in BPF or mixed mode.

## Risks
All state is process-global, so concurrent BPF timerlat sessions in one process are unsupported. `timerlat_bpf_wait()` does not check `ring_buffer__new()` failure before polling. Action program registration requires an exact symbol name and compatible BPF program type/context.

## Test/Build Signals
Build signals are `HAVE_BPF_SKEL`, generated skeleton inclusion, and successful link with libbpf. Runtime signals include successful skeleton load/attach, nonzero map reads, ring-buffer poll on threshold, restart clearing stop state, and action program loading.
