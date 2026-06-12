# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/spinlock.h

## Purpose
This header implements the standalone ticket spinlock used inside nVHE EL2 code, independent of the host kernel's regular locking infrastructure.

## Important APIs/Data Structures
- `hyp_spinlock_t` is a 32-bit owner/next ticket union.
- Exposes `hyp_spin_lock_init()`, `hyp_spin_lock()`, `hyp_spin_unlock()`, `hyp_spin_is_locked()`, and `hyp_assert_lock_held()`.
- Uses `DEFINE_HYP_SPINLOCK` and unlocked initializers for static lock definition.

## Control Flow
- `hyp_spin_lock()` atomically increments the next ticket using LL/SC or LSE, then spins with `wfe` on the owner field until the ticket is served.
- `hyp_spin_unlock()` increments the owner ticket using release semantics.
- Debug builds optionally assert lock ownership after protected mode is fully initialized.

## Dependencies
- Depends on ARM atomic and alternative patching macros from `asm/lse.h` and `asm/alternative.h`.
- Uses the pKVM static key `kvm_protected_mode_initialized` in debug assertions.

## Integration Points
- This lock primitive backs allocator, VM table, and memory-protection data structures throughout nVHE code.

## Risks
- As an EL2-local locking primitive, any memory-ordering bug here undermines all protected-memory metadata updates.
- Debug assertions intentionally skip early boot before concurrent EL2 entry is possible.

## Test/Build Signals
- Alternative LL/SC versus LSE sequences are selected at build/runtime based on CPU support.
- Functional validation is indirect through all concurrent nVHE codepaths; lock bugs would be severe and non-local.
