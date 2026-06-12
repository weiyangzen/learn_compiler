# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_preempt.h

## Purpose
`a6xx_preempt.h` provides inline helpers shared by A6xx and A8xx preemption implementations. It centralizes atomic preemption-state management, deferred ringbuffer write-pointer restoration, and next-ring selection.

## Important APIs/data structures
- `try_preempt_state()` performs an atomic compare-and-exchange on `a6xx_gpu->preempt_state` and reports whether the expected old state was observed.
- `set_preempt_state()` forces a new preemption state with memory barriers before and after the atomic write.
- `update_wptr()` writes a ring's latest WPTR to `REG_A6XX_CP_RB_WPTR` when `ring->restore_wptr` is set.
- `get_next_ring()` scans `gpu->rb[]` in priority order and returns the first non-empty ringbuffer, treating the current ring as empty when its fence already matches `a6xx_gpu->last_seqno[i]`.
- The helpers assume `struct a6xx_gpu`, `struct msm_gpu`, and `struct msm_ringbuffer` fields from surrounding Adreno headers.

## Control flow
- Preemption trigger/IRQ code uses `try_preempt_state()` to gate state-machine transitions without taking a global mutex.
- Callers use `set_preempt_state()` when they know no concurrent transition should be allowed or after they have already serialized the path.
- `update_wptr()` locks `ring->preempt_lock`, reads the computed WPTR, writes the hardware register through `a6xx_fenced_write()`, clears `restore_wptr`, and unlocks.
- `get_next_ring()` locks each ring long enough to compare software WPTR and hardware RPTR, then returns immediately on the first ring with pending work.

## Dependencies
- Depends on atomic operations, SMP atomic barriers, spinlocks, IRQ save/restore helpers, and A6xx register write helpers.
- Assumes inclusion after headers that define `enum a6xx_preempt_state`, `to_adreno_gpu()`, `to_a6xx_gpu()`, `get_wptr()`, `REG_A6XX_CP_RB_WPTR`, and `BIT()`.
- Shared by `a6xx_preempt.c` and `a8xx_preempt.c`; the latter still uses the A6xx WPTR register helper for ring write-pointer restoration.

## Integration points
- This header is the common state-machine substrate for context switching across Adreno generations that reuse `struct a6xx_gpu`.
- `get_next_ring()` connects preemption policy to DRM scheduler ring order: lower index rings are considered first.
- `update_wptr()` is used after a switch completes or when no switch is needed, closing the loop with submit-time `ring->restore_wptr` handling.

## Risks
- The header has no include guard in the shown file content, so it relies on controlled inclusion patterns and may be fragile if included multiple times in the same translation unit.
- `update_wptr()` hard-codes the A6xx WPTR register; this is currently used by A8xx too, so any future register divergence needs careful split.
- `get_next_ring()` depends on ring lock discipline around `restore_wptr`, memptr fences, and pointer reads; changing submit-side locking can introduce stale emptiness decisions.
- Because helpers are inline, compile errors appear in each including C file, and behavior changes affect both A6xx and A8xx preemption paths.

## Test/build signals
- Building both `a6xx_preempt.c` and `a8xx_preempt.c` validates symbol availability and type assumptions.
- Runtime tests should confirm that preemption requests are neither lost during concurrent submissions nor repeated unnecessarily when the selected ring is already current.
- Tracepoints and ringbuffer RPTR/WPTR movement are the practical validation signals for `get_next_ring()` and `update_wptr()`.
