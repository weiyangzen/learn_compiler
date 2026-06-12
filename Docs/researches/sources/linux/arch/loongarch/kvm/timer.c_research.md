# Research: sources/linux/arch/loongarch/kvm/timer.c

## Purpose
This file virtualizes the LoongArch guest timer by switching between hardware timer state while a vCPU runs and an hrtimer-backed software model while the vCPU is blocked or out of guest context.

## Important APIs/Data Structures
Key functions are `kvm_init_timer()`, `kvm_restore_timer()`, `kvm_save_timer()`, and the hrtimer callback `kvm_swtimer_wakeup()`. The implementation uses `vcpu->arch.swtimer`, `timer_mhz`, `expire`, and guest CSR state for `TCFG`, `TVAL`, and `ESTAT`.

## Control Flow
`kvm_init_timer()` seeds the per-vCPU timer frequency and zeroes guest TVAL. On vCPU load, `kvm_restore_timer()` disables the live guest timer, restores timer-related CSRs, handles one-shot edge cases where TVAL has wrapped to `-1`, and either programs the remaining ticks directly or requeues periodic interrupts. On vCPU put, `kvm_save_timer()` snapshots timer CSRs and, if enabled, `_kvm_save_timer()` derives a future expiry and arms the software hrtimer when the vCPU is blocking.

## Dependencies
It depends on LoongArch timer CSR helpers, high-resolution timers, `calc_const_freq()` in `vcpu.c` setup, and interrupt injection through `kvm_queue_irq(vcpu, INT_TI)`. The code also assumes the vCPU blocking state is visible through `kvm_vcpu_is_blocking()`.

## Integration Points
`vcpu.c` calls `kvm_init_timer()` on vCPU creation and `kvm_restore_timer()`/`kvm_save_timer()` on load/put. `interrupt.c` turns queued `INT_TI` requests into guest CSR-visible timer interrupts.

## Risks
The one-shot vs periodic expiration logic is subtle and architecture-specific; mishandling TVAL wraparound can create duplicate or lost timer interrupts. Timer save/restore also depends on preemption and vCPU blocking state being correct, otherwise wall-clock drift or delayed wakeups appear.

## Test/Build Signals
Correct guest timer behavior under block/unblock, periodic mode, and migration-like load/put cycles is the main runtime signal. The hrtimer callback path is also observable through pending `INT_TI` delivery.
