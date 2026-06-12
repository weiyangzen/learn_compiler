# Research: sources/linux/arch/powerpc/include/asm/idle.h

## Purpose
Provides pSeries-specific idle accounting helpers. It snapshots PURR/SPURR on idle entry and updates LPAR wait-state accounting on idle exit or while sampled mid-idle.

## Important APIs/Data Structures
- Per-CPU variables: `idle_spurr_cycles`, `idle_entry_purr_snap`, and `idle_entry_spurr_snap`.
- Entry/exit helpers: `pseries_idle_prolog()` and `pseries_idle_epilog()`.
- Sampling/accounting helpers: `snapshot_*`, `update_idle_*_accounting()`, `read_this_idle_purr()`, and `read_this_idle_spurr()`.

## Control Flow
- On idle entry, the runlatch is disabled, PURR/SPURR are snapshotted, and `lppaca->idle` is set.
- On idle exit, elapsed PURR/SPURR are accumulated, the idle flag is cleared, and the runlatch is restored.
- Mid-idle reads first refresh accounting to include the currently open idle interval, then take a new snapshot.

## Dependencies
- Depends on `asm/runlatch.h`, `asm/paca.h`, PURR/SPURR SPR access, and `lppaca` layout.
- Only present for `CONFIG_PPC_PSERIES`.

## Integration Points
- Used by pSeries idle loops and CPU accounting paths that report idle PURR/SPURR usage.
- Communicates idleness to the hypervisor through `lppaca->idle`.

## Risks
- Accounting correctness depends on exact entry/exit ordering.
- Mid-idle reads are stateful and must resnapshot after updating.
- Hypervisor-facing `lppaca` fields make this sensitive to LPAR ABI expectations.

## Test/Build Signals
- Build coverage is tied to pSeries support.
- Runtime validation should compare idle accounting against expected PURR/SPURR deltas across idle transitions.
