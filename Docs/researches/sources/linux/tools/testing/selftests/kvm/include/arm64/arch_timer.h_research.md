# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/arch_timer.h

## Purpose
This header provides arm64 KVM selftest guest helpers for the ARM generic virtual and physical timers, including counter conversion, timer register access, and timer IRQ discovery from KVM vCPU device attributes.

## Important APIs/Data Structures
- `enum arch_timer` selects `VIRTUAL` or `PHYSICAL`.
- `CTL_ENABLE`, `CTL_IMASK`, and `CTL_ISTATUS` describe timer control bits.
- `msec_to_cycles()`, `usec_to_cycles()`, and `cycles_to_usec()` convert through `CNTFRQ_EL0`.
- Inline helpers access `CNTV*` or `CNTP*` registers for count, compare value, timer value, and control.

## Control Flow
The helper functions switch on timer type and either read/write the virtual timer registers or physical timer registers. Invalid timer types call `GUEST_FAIL()`. Counter reads and timer writes include `isb()` where needed for ordering. `timer_set_next_cval_ms()` reads the current count, adds converted milliseconds, and writes compare value; `timer_set_next_tval_ms()` writes a converted relative timer value.

## Dependencies
The header depends on `processor.h` for `read_sysreg`, `write_sysreg`, `GUEST_FAIL`, `isb`, `struct kvm_vcpu`, and `vcpu_has_el2()`. It also depends on KVM ARM timer device attributes.

## Integration Points
Guest code includes this header to program generic timers directly. Host-side helper calls `vcpu_get_vtimer_irq()` and `vcpu_get_ptimer_irq()` query `KVM_ARM_VCPU_TIMER_CTRL`, selecting hypervisor timer IRQ attributes when the vCPU has EL2.

## Risks
All conversions use integer arithmetic and can truncate sub-cycle values. The helpers assume `CNTFRQ_EL0` is readable and stable. Timer IRQ selection must match the vCPU EL2 configuration, or tests can inject/check the wrong interrupt.

## Test/Build Signals
This header has no standalone test. Build success requires arm64 sysreg names and KVM timer attributes to be defined; runtime failures appear through `GUEST_FAIL()` or device-attribute helper assertions in including tests.
