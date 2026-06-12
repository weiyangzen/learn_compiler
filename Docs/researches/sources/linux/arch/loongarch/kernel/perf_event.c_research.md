# Research: sources/linux/arch/loongarch/kernel/perf_event.c

## Purpose
Implements LoongArch PMU support for perf: hardware event mapping, counter allocation, interrupt-driven overflow handling, and user/kernel callchain capture.

## Important APIs/data structures
- `struct loongarch_pmu` describes hardware limits, counter accessors, and event maps.
- `struct cpu_hw_events` stores per-CPU active events, used counters, and cached control registers.
- `perf_callchain_user()` and `perf_callchain_kernel()` provide architecture callchain walking.
- The registered `struct pmu pmu` supplies `event_init`, `add`, `del`, `start`, `stop`, and `read`.

## Control flow
- Initialization reads CPUCFG PMU capabilities, sets the PMU descriptor, clears counters on all CPUs, and registers the PMU as `"cpu"`.
- Event creation validates event type, reserves the shared overflow IRQ on first use, translates hardware/cache/raw events into architecture event IDs, computes privilege filters, and checks group counter availability.
- Adding an event allocates a free counter, disables its hardware slot, stores the event in per-CPU state, and optionally starts it.
- Start/stop paths program the sample period around the PMU overflow bit convention, enable or pause counting, and keep software counts synchronized with hardware.
- Overflow IRQ handling pauses local counters, scans used counters for the overflow bit, updates counts, re-arms periods, calls `perf_event_overflow()`, and resumes counters.

## Dependencies
- Generic perf core, per-CPU IRQ handling, scheduler task-stack helpers, unwind infrastructure, and LoongArch CSR accessors.
- Register ABI helpers in `perf_regs.c` and generic stack walking support for callchains.

## Integration points
- Supports both generic perf event types and raw events; userspace `perf` relies on the event maps and cache aliases.
- The PMU IRQ is per-CPU and shared, so lifecycle management depends on accurate active-event reference counting.
- Kernel and user callchains integrate with LoongArch frame/unwind conventions.

## Risks
- The implementation only touches hardware counters 0-3 even though the software arrays allow more; this assumes current LoongArch PMUs expose at most four actual CSR-addressable counters.
- Cache event aliases are approximate in places where hardware cannot distinguish read/write accesses.
- Counter pause/resume behavior must stay synchronized with perf core expectations or counts drift under interrupts and multiplexing.

## Test/build signals
- Boot log prints PMU name, counter count, and counter width.
- Working `perf stat`/`perf record` on cycles, instructions, cache, branch, and raw events is the practical runtime signal.
- Overflow sampling correctness is visible through interrupts firing and stable sample periods.
