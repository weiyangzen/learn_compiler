# Research: sources/linux/arch/arm64/kvm/hyp_trace.c

## Purpose
This file is the host-side control plane for nVHE hypervisor tracing. It registers a remote trace source, allocates and shares trace buffers with hyp, maintains a host-to-hyp clock conversion model, exposes tracefs hooks, and initializes hypervisor event IDs.

## Important APIs/Data Structures
- Clock state: `struct hyp_trace_clock`.
- Buffer state: `struct hyp_trace_buffer`.
- Buffer lifecycle: `hyp_trace_load()`, `hyp_trace_unload()`, `hyp_trace_buffer_alloc_bpages_backing()`, `hyp_trace_buffer_share_hyp()`.
- Tracing controls: `hyp_trace_enable_tracing()`, `hyp_trace_enable_event()`, `hyp_trace_swap_reader_page()`, `hyp_trace_reset()`.
- Init path: `kvm_hyp_trace_init()`, `hyp_trace_init_events()`.
- Trace-remote callback table: `trace_remote_callbacks`.

## Control Flow
- `kvm_hyp_trace_init()` bails out on in-hyp kernels, rejects unsupported architected-timer workaround configurations, initializes event IDs, and registers the remote trace source.
- Buffer loading allocates a descriptor, maps it into hyp, allocates backing pages, allocates per-CPU ring buffers, shares pages with hyp, and then invokes `__tracing_load`.
- Clock management uses delayed work:
  - collect a synchronized boot-time/cycle snapshot,
  - estimate `mult`/`shift`,
  - warn if drift exceeds microsecond-level precision,
  - push updated conversion parameters into hyp with `__tracing_update_clock`.
- Event enable either calls into hyp directly in protected mode or temporarily remaps the event’s backing page and updates the shared atomic enable bit from the host.

## Dependencies
- Uses `trace_remote`, `tracefs`, and `simple_ring_buffer` infrastructure from the host kernel.
- Uses KVM hyp-call hooks such as `kvm_call_hyp_nvhe(__tracing_...)`.
- Depends on `create_hyp_mappings()`, `kvm_share_hyp()`, and `kvm_unshare_hyp()` from the MMU layer.
- Pulls event metadata from `<asm/kvm_define_hypevents.h>`.

## Integration Points
- Integrates with tracefs as the external control surface.
- Depends on hyp-side tracing code honoring the descriptor layout and event ID numbering.
- Uses KVM MMU/hyp-sharing services to expose host-allocated buffers to EL2.

## Risks
- Buffer sharing and unsharing are multi-step operations; partial failure cleanup must stay balanced.
- The clock conversion model is recalibrated from snapshots and can drift; the code explicitly warns when the error exceeds 1 microsecond.
- Unsupported timer errata cause tracing to be disabled early because hyp cannot safely interpret `CNTVCT`.

## Test/Build Signals
- `CONFIG_NVHE_EL2_TRACING` controls whether this code is live through the companion header.
- Runtime warnings (`WARN_ON`, `pr_warn_ratelimited`) provide direct signals for drift and buffer misuse.
- Successful registration with `trace_remote_register()` is the final initialization signal.
