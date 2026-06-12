# Research: sources/linux/lib/percpu-refcount.c

## Purpose
`percpu-refcount.c` implements scalable reference counts that run in fast per-CPU mode while live and switch to atomic mode for kill, drain, and reinitialization.

## Important APIs/Data Structures
- `struct percpu_ref` stores a tagged per-CPU pointer and `struct percpu_ref_data`.
- `struct percpu_ref_data` owns the atomic count, release callback, RCU callback, state flags, and optional switch confirmation.
- Public APIs include `percpu_ref_init()`, `percpu_ref_exit()`, mode switch helpers, `percpu_ref_kill_and_confirm()`, `percpu_ref_is_zero()`, `percpu_ref_reinit()`, and `percpu_ref_resurrect()`.
- `PERCPU_COUNT_BIAS` prevents premature zero during per-CPU to atomic conversion.

## Control Flow
Initialization allocates aligned per-CPU counters and sets either per-CPU live state or atomic/dead state according to flags. Switching to atomic tags the pointer, stores a confirmation callback, takes an extra ref, and schedules an RCU callback that sums all per-CPU counters into the atomic count and drops the bias. Switching back adds the bias, zeros per-CPU counters, and clears the atomic tag with release ordering. Killing marks the ref dead, switches to atomic, and drops the initial ref.

## Dependencies
The code depends on per-CPU allocation, atomic longs, RCU callbacks, wait queues, spinlocks, scheduler context rules, and public helpers from `linux/percpu-refcount.h`.

## Integration Points
Block, filesystem, and lifetime-managed subsystems use percpu refs to allow cheap gets/puts during normal operation and deterministic shutdown through kill/confirm/reinit sequences.

## Risks
The release callback must not sleep because it can run from RCU callback context. Incorrect kill/reinit sequencing can resurrect a live ref or double-kill a dying ref. Mode switching is serialized globally, so misuse can block unexpected contexts. Underflow detection warns but indicates serious lifetime corruption.

## Test/Build Signals
Tests should cover initialization flags, concurrent get/put during mode switches, kill confirmation, sync atomic switch, zero detection after exit, reinit/resurrect behavior, and underflow warnings. Build coverage should include RCU and per-CPU support.

