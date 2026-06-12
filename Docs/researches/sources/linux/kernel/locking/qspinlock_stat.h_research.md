# Research: sources/linux/kernel/locking/qspinlock_stat.h

## Purpose
Adds optional lock event accounting for paravirtualized qspinlocks, including debugfs/proc-style counter reads and PV wait/kick latency instrumentation.

## Important APIs/Data Structures
- Uses `lockevents[]` and `LOCKEVENT_*` IDs from `lock_events.h`.
- Defines `EVENT_COUNT(ev)` convenience macro.
- Per-CPU `pv_kick_time` records when a vCPU was kicked so wake latency can be measured.
- Provides `lockevent_read()`, `lockevent_pv_hop()`, wrapped `__pv_kick()`, and wrapped `__pv_wait()` when both `CONFIG_LOCK_EVENT_COUNTS` and `CONFIG_PARAVIRT_SPINLOCKS` are enabled.

## Control Flow
- `lockevent_read()` sums per-CPU event counters for the requested event ID and formats either a count, average latency, or average hash hops.
- `lockevent_pv_hop()` adds PV hash probe counts to `pv_hash_hops`.
- `__pv_kick()` records kick time and adds kick latency.
- `__pv_wait()` clears the local kick timestamp, waits through the PV hypercall, and records wake latency when a kick timestamp was observed.
- When event counts are disabled, PV hop accounting compiles to a no-op.

## Dependencies
- Depends on lock event infrastructure, scheduler clock, file/simple buffer helpers, per-CPU counters, and paravirt `pv_wait()`/`pv_kick()` hooks.
- Included by `qspinlock.c` before `qspinlock_paravirt.h` so wrapper macros can affect PV code.

## Integration Points
- Provides read callbacks for lock event counter files.
- Instruments PV qspinlock hash and hypercall paths without changing the native qspinlock path.
- Event names and IDs must stay aligned with `lock_events.h`.

## Risks
- Average calculations rely on matching denominator events; missing increments can produce misleading zero or skewed latency output.
- Per-CPU timestamp use assumes kick/wake pairing on the target CPU.
- Instrumentation must remain low overhead and compile away when disabled.

## Test/Build Signals
- Build with `CONFIG_LOCK_EVENT_COUNTS` and `CONFIG_PARAVIRT_SPINLOCKS`.
- Read lock event files and verify counter formatting for counts, `pv_hash_hops`, `pv_latency_kick`, and `pv_latency_wake`.
- Run PV spinlock contention workloads to ensure counters advance without warnings.
