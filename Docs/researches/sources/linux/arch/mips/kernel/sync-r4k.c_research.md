# Research: sources/linux/arch/mips/kernel/sync-r4k.c

## Purpose
- Synchronizes per-CPU MIPS Count registers during secondary CPU bring-up.
- Detects and compensates for counter “warp” where time appears to go backwards across CPUs.

## Important APIs/Data Structures
- Global atomics `start_count`, `stop_count`, and `test_runs` coordinate a two-CPU measurement handshake.
- `sync_lock`, `last_counter`, `max_warp`, `nr_warps`, and `random_warps` track cross-CPU observations.
- `check_counter_warp()` performs the core timing loop.
- `synchronise_count_slave()` is the public secondary-CPU entry point.

## Control Flow
- The boot CPU runs `check_counter_sync_source()` through `smp_call_function_single()`.
- Both CPUs enter `check_counter_warp()` together, compare observed Count values under a raw spinlock, and record backward jumps.
- If warps are observed, the secondary adjusts its Count register and retries until the test passes or retries are exhausted/random.

## Dependencies
- Depends on `mips_hpt_frequency`, CP0 Count/Compare accessors, SMP call-function support, and NMI watchdog touching.

## Integration Points
- Called from generic secondary startup in `smp.c` before the CPU is marked online.
- Feeds directly into the architecture timer/clock correctness story for SMP systems.

## Risks
- Assumes a two-CPU handshake model per sync operation; unusual bring-up ordering or broken timer hardware can still leave counters divergent.
- Adjusting Count backward or forward is hardware-sensitive and only happens after heuristically observed warp measurements.

## Test/Build Signals
- Build signal is the exported `synchronise_count_slave()` symbol.
- Runtime signals are the `Counter synchronization ... passed` or warp-warning log messages during CPU bring-up.
