# Research: sources/linux/arch/x86/mm/mmio-mod.c

## Purpose
Implements the mmiotrace frontend module that tracks `ioremap()`/`iounmap()` activity, installs kmmio probes on mapped MMIO ranges, decodes faulting instructions, and emits MMIO read/write/map/unmap trace records.

## Important APIs/data structures
- Trace state:
  - `struct trap_reason`: per-CPU nesting/type/IP/address state for an active MMIO trap.
  - `struct remap_trace`: links one ioremap region to a `kmmio_probe`, physical base, and trace ID.
  - Per-CPU `pf_reason` and `cpu_trace`.
- Public hooks: `mmiotrace_ioremap()`, `mmiotrace_iounmap()`, `mmiotrace_printk()`, `enable_mmiotrace()`, `disable_mmiotrace()`.
- Probe callbacks: `pre()` and `post()`.
- Control/locking: `mmiotrace_mutex`, `trace_lock`, `mmiotrace_enabled`, `trace_list`, module params `filter_offset`, `nommiotrace`, `trace_pc`.

## Control flow
When an ioremap occurs and tracing is enabled, `mmiotrace_ioremap()` filters by physical offset if requested and delegates to `ioremap_trace_core()`. That allocates a `remap_trace`, emits an `MMIO_PROBE` mapping event, appends the trace to `trace_list`, and registers a `kmmio_probe` unless `nommiotrace` disables actual trap-based access tracing.

On a trapped access, `kmmio` calls `pre()`, which decodes the instruction type and width using helpers from `pf_in.h`, fills per-CPU trace state with physical address, map ID, optional PC, and write value if applicable. After single-step completion, `post()` collects readback values for register reads and emits the final MMIO RW event.

`mmiotrace_iounmap()` locates the corresponding trace by virtual base, unregisters its kmmio probe, emits an `MMIO_UNPROBE` event, waits for RCU grace period, and frees the trace. `enable_mmiotrace()` initializes kmmio and optionally forces a near-uniprocessor environment by offlining CPUs; `disable_mmiotrace()` flips the enabled flag, purges any still-mapped traces, restores CPUs, and shuts kmmio down.

## Dependencies
- Low-level kmmio probe engine from `kmmio.c`.
- Instruction decoder helpers from local `pf_in.h`.
- MMIO relay/trace output helpers such as `mmio_trace_rw()` and `mmio_trace_mapping()`.
- CPU hotplug APIs when `CONFIG_HOTPLUG_CPU` is enabled.

## Integration points
- Called by `ioremap.c` on map/unmap events.
- Uses kmmio callbacks to transform raw page faults into semantically decoded MMIO trace records.
- Exposes an operational enable/disable boundary for mmiotrace tooling.

## Risks
- Trace accuracy depends on instruction decoding and single-step correctness; unsupported or misdecoded instructions fall back to `MMIO_UNKNOWN_OP`.
- Multi-CPU execution can miss events while a page is temporarily disarmed for single-step, which is why the module tries to offline other CPUs.
- Mismatched pre/post nesting is treated as fatal because it implies corrupted tracing state.

## Test/build signals
- Runtime signals include `enabled/disabled` messages, map/unmap trace output, and warnings when CPUs cannot be offlined or when stale traces are purged.
- Good validation covers repeated map/unmap cycles, traced reads and writes of multiple widths, and operation with `nommiotrace`, `trace_pc`, and `filter_offset` settings.
