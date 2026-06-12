# Research: sources/linux/arch/x86/events/intel/bts.c

## Purpose
This file implements the Intel Branch Trace Store perf PMU (`intel_bts`). It manages AUX-buffer-backed branch tracing through the CPU debug-store mechanism, including buffer layout, PMU lifecycle, PMI-driven buffer rotation, and local enable/disable coordination around scheduling and interrupt contexts.

## Important APIs/Data Structures
- `struct bts_ctx`: per-CPU runtime state containing the active AUX output handle, saved debug-store register values, and a small BTS state machine.
- BTS state machine values: `BTS_STATE_STOPPED`, `BTS_STATE_INACTIVE`, and `BTS_STATE_ACTIVE`.
- `struct bts_buffer`: metadata for an AUX buffer, including physical sub-buffers, snapshot/overwrite mode, logical head/data size, and current physical-buffer selection.
- `bts_buffer_setup_aux()` / `bts_buffer_free_aux()`: allocate and describe the BTS-specific AUX buffer view from perf-provided pages.
- `bts_event_init()`, `bts_event_add()`, `bts_event_start()`, `bts_event_stop()`, `bts_event_del()`: perf PMU lifecycle for BTS events.
- `intel_bts_interrupt()`: PMI handler path that finalizes the current AUX chunk, allocates the next one, and stops tracing if space management fails.
- `intel_bts_enable_local()` / `intel_bts_disable_local()`: per-CPU helpers used to pause or resume tracing without destroying the perf AUX transaction.

## Control Flow
Early initialization starts in `bts_init()`. It requires debug-store support (`X86_FEATURE_DTES64`), BTS capability (`X86_FEATURE_BTS`), and rejects systems with PTI because the hardware write path conflicts with the address-space assumptions this driver relies on. It allocates per-CPU `bts_ctx`, fills out the `bts_pmu` callbacks/capabilities, and registers the PMU as `intel_bts`.

Event setup begins with `bts_event_init()`. It accepts only events targeting this PMU, rejects unprivileged kernel-excluded tracing on paranoid systems through `perf_allow_kernel()`, acquires BTS/LBR exclusivity with `x86_add_exclusive()`, reserves generic x86 PMU hardware, and installs `bts_event_destroy()` as cleanup.

When an event is started, `bts_event_start()` opens a perf AUX transaction with `perf_aux_output_begin()`, calls `bts_buffer_reset()` to pick usable contiguous space, snapshots the CPU’s existing debug-store BTS pointers, marks tracing active for itrace, and then calls `__bts_event_start()`. That lower-level helper programs debug-store buffer pointers via `bts_config_buffer()`, publishes `BTS_STATE_ACTIVE`, and enables BTS in hardware with privilege and interrupt bits derived from the perf attributes.

Stopping flows through `bts_event_stop()`. It transitions hardware to stopped or inactive, updates the logical head using `bts_update()`, finalizes AUX output if needed, restores the previous debug-store BTS pointers, and marks the perf event stopped.

Interrupt-time flow lives in `intel_bts_interrupt()`. If the BTS write pointer reached the interrupt threshold, the handler updates buffer progress, closes the current AUX chunk, tries to begin a new one, and either reconfigures the next region or forces `BTS_STATE_STOPPED` if space management fails.

Overwrite/snapshot versus normal mode is handled inside `bts_buffer_setup_aux()`, `bts_buffer_reset()`, and `bts_update()`. Snapshot mode forbids multi-buffer scatter-gather layouts and suppresses PMI-driven refill behavior, while normal mode tracks safe write margins and explicit padding between physical segments.

## Dependencies
- Linux perf AUX-buffer APIs, debug-store structures, debugfs/device support, and page allocation helpers.
- Intel/x86 perf internals from `../perf_event.h`, including `intel_pmu_enable_bts()` and `intel_pmu_disable_bts()`.
- Per-CPU `cpu_hw_events` debug-store state.
- Generic x86 PMU exclusivity and hardware reservation helpers `x86_add_exclusive()`, `x86_del_exclusive()`, `x86_reserve_hardware()`, and `x86_release_hardware()`.

## Integration Points
- Registers a standalone itrace-capable PMU named `intel_bts` with AUX-buffer callbacks.
- Shares exclusivity accounting with other branch-tracing facilities such as LBR/PT via x86 perf core helpers.
- Uses the CPU debug-store area already managed by the broader Intel perf implementation.
- Exposes traced branch data through perf AUX output rather than standard counter samples.

## Risks
- PTI incompatibility is absolute in this implementation; enabling BTS on such systems would break the addressing model used for hardware writes.
- State transitions rely on careful ordering between `bts->state` and `bts->handle.event`; races here would show up as lost AUX data or tracing left enabled after teardown.
- Buffer management is subtle because physical pages may have varying orders, record alignment must stay at 24 bytes, and overwrite mode forbids multi-buffer layouts.
- `bts_event_init()` explicitly notes a kernel-address leakage hazard even when CPL0 tracing is disabled, making permission checks security-sensitive.
- PMI refill failure forces tracing to stop; under heavy trace load this becomes a functional limit rather than a recoverable slowdown.

## Test/Build Signals
- Build success requires the Intel perf core interfaces, debug-store definitions, and perf AUX APIs to remain compatible.
- Runtime success should show `intel_bts` PMU registration on supported Intel systems without PTI, successful AUX-buffer setup, and interrupt-driven trace continuation in non-snapshot mode.
- Expected failure signals are clean `-ENODEV` returns on CPUs lacking `DTES64`/`BTS` or with PTI enabled, `-EBUSY` on exclusivity conflicts, and `-EINVAL` when AUX startup fails after a requested immediate start.
