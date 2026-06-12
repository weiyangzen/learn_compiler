# Research: sources/linux/arch/x86/xen/multicalls.c

## Purpose
Implements batched Xen hypercalls for x86 PV code. It amortizes trap overhead by collecting multiple hypercall operations plus sidecar argument storage and deferred callbacks in a per-CPU buffer, then flushing them as a single multicall.

## Important APIs/Data Structures
- `struct mc_buffer`: per-CPU command/argument/callback ring with fixed capacities `MC_BATCH` and `MC_ARGS`.
- `struct mc_debug_data`: optional per-CPU debug capture of caller sites and argument blobs.
- `xen_mc_flush()`: submits buffered work, handles singleton fast path, runs callbacks, and reports failures.
- `__xen_mc_entry()`: allocates a new multicall slot and argument storage.
- `xen_mc_extend_args()`: extends the previous multicall's argument payload when batching repeated operations.
- `xen_mc_callback()`: queues post-flush callbacks.

## Control Flow
Callers running in non-preemptible context acquire space through `__xen_mc_entry()`. If the batch or arg area is full, the buffer is flushed first. `xen_mc_extend_args()` can append more arguments to the most recent compatible operation. `xen_mc_flush()` disables interrupts, traces the flush, optionally snapshots debug data, and either issues one direct hypercall or a Xen multicall. After submission it logs failures, resets indices, and executes any deferred callbacks.

## Dependencies
- Xen hypercall ABI and multicall entry structures.
- Per-CPU storage, jump labels, early params, tracepoints, and debugfs-style diagnostics through printk.

## Integration Points
- Core dependency of PV MMU and CPU descriptor code, especially `mmu_pv.c` and `enlighten_pv.c`.
- Optional early param `xen_mc_debug` enables richer failure diagnostics for batched operations.

## Risks
- Requires non-preemptible callers and carefully bounded fixed-size buffers; misuse causes `BUG_ON`.
- Failure handling is intentionally harsh because multicall errors often mean internal state divergence.
- Callback execution happens after the batch is reset but still inside the flush path, so callback users must keep work short and safe.

## Test/Build Signals
- Enabled unconditionally for PV builds through the Xen Makefile.
- `early_param("xen_mc_debug", ...)` and `early_initcall(mc_debug_enable)` are visible debug/test hooks.
- Tracepoints `trace_xen_mc_*` and detailed failure logging are the main runtime observability signals.
