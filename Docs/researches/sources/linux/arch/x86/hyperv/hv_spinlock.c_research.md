# Research: sources/linux/arch/x86/hyperv/hv_spinlock.c

## Purpose
This file enables Hyper-V-specific paravirtual queued spinlock behavior so blocked vCPUs can yield efficiently and be kicked with Hyper-V-friendly IPIs.

## Important APIs/Data Structures
- `hv_qlock_wait()` is the wait hook that tells Hyper-V a vCPU is idle by reading `HV_X64_MSR_GUEST_IDLE`.
- `hv_qlock_kick()` sends the wakeup IPI.
- `hv_init_spinlocks()` wires the Hyper-V wait/kick hooks into `pv_ops_lock`.
- `hv_vcpu_is_preempted()` exists to satisfy the PV spinlock interface but currently always returns false.

## Control Flow
- Early boot can disable the feature with `hv_nopvspin`.
- Init checks the local APIC presence and required Hyper-V feature/hint bits.
- If supported, it initializes the PV lock hash and installs Hyper-V-specific queued-spinlock slowpath hooks.
- During contention, waiters disable interrupts, verify the lock byte is unchanged, and then read the guest-idle MSR so the hypervisor may deschedule the vCPU until an IPI arrives.

## Dependencies
- Depends on paravirt spinlock infrastructure, APIC IPI delivery, and Hyper-V MSR definitions.

## Integration Points
- Called from Hyper-V platform setup so the generic queued spinlock implementation can use Hyper-V wait/kick semantics.
- Uses `PV_CALLEE_SAVE_REGS_THUNK` glue to match paravirt calling conventions.

## Risks
- The wait path is race-sensitive; the interrupt disable and recheck are essential to avoid sleeping after unlock.
- Returning `false` from `hv_vcpu_is_preempted()` means the optimization set is intentionally limited.

## Test/Build Signals
- Boot logs indicate whether PV spinlocks were enabled or disabled.
- Useful runtime signals are lower lock-wait CPU burn and correct progress under heavy contended locking on Hyper-V guests.
