# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/trace.c

## Purpose
This file implements the nVHE EL2 tracing backend. It loads a host-provided trace descriptor, admits and pins shared backing pages when necessary, manages per-CPU simple ring buffers, exposes enable/reset/swap-reader controls, and updates the trace clock used in entries.

## Important APIs/data structures
- `struct hyp_trace_buffer` holds the per-CPU ring-buffer array, backing-page allocation, and a global spinlock.
- `tracing_reserve_entry()` and `tracing_commit_entry()` are the fast-path writer APIs used by tracepoints.
- `__tracing_load()`, `__tracing_unload()`, `__tracing_enable()`, `__tracing_swap_reader()`, `__tracing_update_clock()`, and `__tracing_reset()` are the host-visible control operations.
- Descriptor validation is handled by `hyp_trace_desc_validate()`.

## Control flow
- `__tracing_load()` temporarily admits the descriptor memory, validates layout and per-CPU ordering, then under lock loads backing pages and initializes each CPU’s ring buffer mapping.
- When protected KVM is enabled, buffer backing pages are donated to hyp and shared pages referenced by descriptor page arrays are pinned/unpinned around ring-buffer mapping operations.
- Enable/disable, swap-reader, and reset operations all take the same global lock and fail with `-ENODEV` or `-EINVAL` when the buffer is absent or the CPU index is invalid.
- `__tracing_update_clock()` waits until no CPU is in the `SIMPLE_RB_WRITING` state before swapping the clock bank.

## Dependencies
- Uses `simple_ring_buffer.c` directly for the core buffer implementation.
- Integrates with `mem_protect.c` for host-to-hyp donation and pin/unpin behavior, and with `nvhe/clock.h` for timestamp generation.
- Per-CPU layout relies on `hyp_nr_cpus` from `setup.c`.

## Integration points
- `hyp-main.c` exposes the `__tracing_*` functions as host hypercalls.
- Tracepoint call sites elsewhere in nVHE code use `tracing_reserve_entry()` / `tracing_commit_entry()` once tracing is loaded.
- Build-time tracing section layout in `hyp.lds.S` complements this runtime buffer implementation.

## Risks
- The descriptor and backing sizes are host-provided and therefore untrusted; validation must stay aligned with the ring-buffer layout contract.
- Loading and unloading change ownership of backing memory in protected mode, so cleanup bugs could strand pages or leave writable aliases.
- Clock updates spin-wait on active writers, which is simple but can stall if a CPU wedges inside a write critical section.

## Test/build signals
- Input validation returns explicit `-EINVAL`/`-ENODEV`, which are visible to the host control plane.
- The direct inclusion of `simple_ring_buffer.c` is a build signal that this file is tightly coupled to one concrete ring-buffer implementation rather than an abstract interface.
