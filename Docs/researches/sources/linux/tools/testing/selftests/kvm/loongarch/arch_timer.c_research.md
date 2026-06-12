# Research: sources/linux/tools/testing/selftests/kvm/loongarch/arch_timer.c

## Purpose
Implements LoongArch architecture-specific timer test hooks for the shared KVM timer test framework. It validates time count monotonicity, periodic timer IRQs, one-shot timer IRQs, and timer emulation through `idle`.

## Important APIs/Data Structures
- `guest_irq_handler()` handles timer interrupts, validates `INT_TI`, updates per-vCPU shared data, and clears `CSR_TINTCLR_TI`.
- Guest test helpers are `guest_time_count_test()`, `guest_test_period_timer()`, `guest_test_oneshot_timer()`, and `guest_test_emulate_timer()`.
- `guest_code()` runs all timer checks and reports done.
- `test_vm_create()` creates the VM/vCPUs, initializes descriptor tables, installs the interrupt handler, and syncs `test_args`.
- `test_vm_cleanup()` frees the VM.

## Control Flow
Guest code first checks that the timer count starts within an expected early window and monotonically increases. It then enables timer interrupts and local IRQs. Periodic mode sets a repeating timer and waits through configured periods until the handler decrements `nr_iter` to zero. One-shot mode arms a new compare value each iteration and verifies the handler count. Emulation mode disables IRQs, executes `idle`, verifies the timer interrupt is pending, clears it, and checks elapsed cycles.

## Dependencies
Includes LoongArch timer, KVM utility, processor, timer-test, and ucall headers. Uses CSR accessors, `vcpu_shared_data`, `test_args`, timer conversion helpers, descriptor-table initialization, and exception handler installation.

## Integration Points
This file supplies the architecture hooks expected by the generic timer test harness. It relies on the common ucall layer for `GUEST_DONE` and guest assertions.

## Risks
Timing margins are sensitive to host scheduling and virtual timer accuracy. The interrupt handler assumes only timer interrupts arrive on the installed path. Emulation mode depends on `idle 0` behavior and pending timer IRQ state.

## Test/Build Signals
Runtime pass requires all vCPUs to complete `GUEST_DONE` without timer assertion failures. Failures recommend increasing the error margin through the shared timer test options.
