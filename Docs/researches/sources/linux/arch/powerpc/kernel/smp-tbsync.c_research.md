# Research: sources/linux/arch/powerpc/kernel/smp-tbsync.c

## Purpose
Provides a generic software timebase synchronization algorithm for SMP PowerPC systems when firmware or platform code does not guarantee aligned timebase registers across CPUs.

## Important APIs/data structures
- Global `tbsync` shared structure:
  stores candidate timebase values, contest marks, handshake flags, ack flags, and a race result used to judge which CPU reached a deadline first.
- `smp_generic_take_timebase()`: secondary CPU loop that waits for commands, optionally sets its TB, and participates in timing contests.
- `smp_generic_give_timebase()`: primary CPU algorithm that searches for the best TB offset and then terminates the secondary loop.
- `start_contest()`: runs repeated timing contests using commands `kSetAndTest` or `kTest`.
- `enter_contest()`: busy loop that records whether the local or remote CPU reached a mark first.

## Control flow
- The boot CPU allocates and initializes the shared `tbsync` block, sets `running`, and waits for the secondary CPU to acknowledge.
- `smp_generic_give_timebase()` then performs a binary search over a candidate offset range to find a timebase value that best aligns the CPUs.
- Each search step uses `start_contest()`, which publishes a TB target and mark, synchronizes with the secondary via `handshake`/`ack`, then both sides race until the mark.
- The secondary CPU, inside `smp_generic_take_timebase()`, waits for commands, optionally performs `set_tb()`, and records its race outcome.
- After convergence, the primary runs guard contests to compensate for inaccurate `mttb`, then sends `kExit` and frees the shared block.

## Dependencies
- TB primitives from `asm/time.h`: `get_tb()`, `set_tb()`.
- CPU-local interrupt control: `local_irq_save()`, `local_irq_disable()`, `local_irq_enable()`.
- Allocation and memory ordering: `kzalloc_obj()`, `kfree()`, `mb()`, `rmb()`, `wmb()`, `barrier()`.

## Integration points
- Intended as the generic implementation behind platform `smp_ops->{give,take}_timebase`.
- Closely tied to CPU bringup in `smp.c`, where the boot CPU gives the timebase and a secondary takes it during `start_secondary()`.

## Risks
- Entirely busy-wait based; if either CPU fails to participate, bringup stalls.
- Assumes IRQs are disabled and both CPUs can safely spin on shared memory without interference.
- The search bounds and contest marks are heuristic; unusual hardware timing could reduce precision.
- Shared state is manually synchronized with barriers, so any ordering mistake would create non-deterministic boot failures.

## Test/build signals
- Build signals:
  standalone C file with no Kconfig branching beyond generic SMP/timebase support.
- Runtime signals:
  `pr_debug()` messages expose binary-search progress and final offset when dynamic debug is enabled.
- Useful validation:
  secondary CPU bringup on systems using generic TB sync, monotonic per-CPU clock behavior after boot, and absence of hangs in the handshake loop.
