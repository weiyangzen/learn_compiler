# Research: sources/linux/arch/riscv/kvm/vcpu_timer.c

## Purpose
Implements virtual timer support for RISC-V KVM guests, including both SSTC-backed direct compare programming and hrtimer-based emulation.

## Important APIs/data structures
- `struct kvm_guest_timer` and `struct kvm_vcpu_timer`: VM-wide conversion state and per-vCPU timer state.
- `kvm_riscv_vcpu_timer_next_event()`, `..._init()`, `..._deinit()`, `..._reset()`.
- Save/restore hooks `..._restore()`, `..._sync()`, `..._save()`.
- KVM ONE_REG accessors `kvm_riscv_vcpu_get_reg_timer()` and `..._set_reg_timer()`.

## Control flow
- Initialization chooses either SSTC compare CSR programming or software hrtimer emulation based on host capability.
- Guest timer requests flow through `timer_next_event`, which either writes `VSTIMECMP` or arms an hrtimer after converting guest cycles to nanoseconds.
- Expiry paths either inject `IRQ_VS_TIMER` directly or kick the vCPU to re-evaluate pending state.
- Save/restore paths synchronize `HTIMEDELTA` and `VSTIMECMP`, and use hrtimer blocking/unblocking to avoid missed wakeups when the vCPU is not running.

## Dependencies
- Host timebase and cycle counters (`get_cycles64`, `riscv_timebase`, `riscv_cs_get_mult_shift`).
- KVM interrupt injection helpers and NACL CSR helpers.

## Integration points
- Used by SBI TIME and legacy SBI v0.1 timer handlers.
- Exposed to userspace via KVM ONE_REG timer state.
- VM init invokes `kvm_riscv_guest_timer_init()` to seed conversion factors and time delta.

## Risks
- `set_reg_timer(state)` appears to pass the on/off state value into `timer_next_event`; this is worth scrutiny because the compare value should normally be `t->next_cycles`.
- Split RV32 CSR programming order matters to avoid transient stale compare values.
- Hrtimer/interrupt synchronization must avoid duplicate timer injection or lost wakeups.

## Test/build signals
- Runtime signals are correct SBI timer behavior, timer interrupt delivery, consistent save/restore migration state, and successful operation with and without SSTC.
