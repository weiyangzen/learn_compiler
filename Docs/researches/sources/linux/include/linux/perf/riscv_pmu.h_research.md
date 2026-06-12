# Research: sources/linux/include/linux/perf/riscv_pmu.h

## Purpose
Declares the RISC-V PMU interface between RISC-V hardware/SBI PMU implementations and the Linux perf core.

## Important APIs/Data Structures
`RISCV_MAX_COUNTERS` caps hardware/firmware counter arrays at 64. Constants name SBI and legacy platform devices, reset stop flags, unsupported operations, and guest-event config bits. `struct cpu_hw_events` tracks enabled events, IRQ, used hardware and firmware counter bitmaps, snapshot shared-memory state, and shadow counter values. `struct riscv_pmu` wraps `struct pmu`, PMU name, IRQ handler, counter mask, counter read/index/width/start/stop callbacks, event mapping/init/mapped/unmapped callbacks, CSR index helper, per-CPU hardware events, list node, and power-management notifier.

## Control Flow
Perf schedules an event through RISC-V PMU callbacks that map events, allocate counters, set periods, start/stop counters, update counts, and process overflow interrupts. SBI implementations may query hardware counter width/count and event encodings.

## Dependencies
Includes perf event, ptrace, and interrupt headers. Most declarations are gated by `CONFIG_RISCV_PMU`, with legacy and SBI additions under their own config symbols.

## Integration Points
The header connects generic perf to both SBI-backed and legacy RISC-V PMU platform drivers and to virtual/guest event support.

## Risks
Hardware and firmware counters have separate bitmaps and capabilities; incorrect mapping can allocate the wrong class. Snapshot shared memory introduces lifetime and cache-coherency concerns. Counter width masks must match hardware to avoid overflow accounting errors.

## Test/Build Signals
Builds should cover no-PMU, legacy, and SBI configurations. Runtime perf tests should validate event mapping, counter allocation, period reset, overflow interrupts, snapshot setup, and SBI event info queries.
