# Research: sources/linux/arch/mips/kvm/interrupt.c

## Purpose
This file provides the minimal interrupt-delivery glue for KVM/MIPS. It turns the VCPU's pending-exception bitmaps into callback invocations and exposes a helper for testing whether a virtual timer interrupt is pending.

## Important APIs/Data Structures
- `kvm_mips_deliver_interrupts(struct kvm_vcpu *vcpu, u32 cause)` processes both `pending_exceptions_clr` and `pending_exceptions`.
- `kvm_mips_pending_timer(struct kvm_vcpu *vcpu)` tests the `MIPS_EXC_INT_TIMER` bit in `vcpu->arch.pending_exceptions`.
- The key data structures are `vcpu->arch.pending_exceptions` and `vcpu->arch.pending_exceptions_clr`.
- Delivery/clear operations are delegated through `kvm_mips_callbacks->irq_deliver()` and `irq_clear()`.

## Control Flow
- The function first walks `pending_exceptions_clr` with `for_each_set_bit()` and clears those priorities through the callback table.
- It then walks `pending_exceptions` and injects each pending priority through the corresponding delivery callback.
- Timer state is not computed locally; `kvm_mips_pending_timer()` simply returns whether the timer-priority bit is set.

## Dependencies
- Uses generic KVM structures and MIPS exception-priority constants declared in `interrupt.h`.
- Depends entirely on `kvm_mips_callbacks` for the architecture-specific meaning of "clear" and "deliver".

## Integration Points
- Called from the main guest-exit flow in `mips.c` after emulation and before reentry.
- Timer queries feed both generic KVM helpers and Count/Compare handling in other files.

## Risks
- The file assumes the callback layer knows how to interpret priorities relative to the live guest `cause` value; mistakes there will not be caught locally.
- Ordering matters: clear operations run before delivery. If upstream code sets conflicting bits incorrectly, interrupt state may oscillate.
- There is no local locking here, so callers must ensure bitmap updates are synchronized appropriately.

## Test/Build Signals
- Runtime correctness is visible through whether pending guest interrupts appear and clear as expected.
- Timer-pending behavior can be cross-checked via `kvm_cpu_has_pending_timer()` in `mips.c`.
