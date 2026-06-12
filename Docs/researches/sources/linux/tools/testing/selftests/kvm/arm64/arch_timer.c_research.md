# Research: sources/linux/tools/testing/selftests/kvm/arm64/arch_timer.c

## Purpose
This arm64 split implementation supplies guest timer programming and VM setup for the generic `kvm/arch_timer.c` host driver. It validates virtual and physical timer interrupts using both CVAL and TVAL programming paths.

## Important APIs/data structures
`enum guest_stage` enumerates virtual CVAL, virtual TVAL, physical CVAL, and physical TVAL phases. Globals `vtimer_irq` and `ptimer_irq` hold host-discovered IRQ IDs. Key functions are `guest_configure_timer_action()`, `guest_validate_irq()`, `guest_irq_handler()`, `guest_run_stage()`, `guest_code()`, `test_init_timer_irq()`, `test_vm_create()`, and `test_vm_cleanup()`.

## Control flow
Guest code initializes GICv3, masks timers, enables virtual and physical timer IRQs, and runs all four stages. Each stage programs a timer, waits for the expected period plus margin, and verifies the interrupt handler incremented the iteration count. The IRQ handler acknowledges a GIC interrupt, validates that the right timer fired with the condition met and ISTATUS set, masks the timer, increments shared iteration state, and EOIs the interrupt. Host setup creates vCPUs, installs descriptor tables and the IRQ handler, optionally applies `KVM_ARM_SET_COUNTER_OFFSET`, discovers timer IRQ IDs, and syncs shared globals.

## Dependencies
The file depends on `arch_timer.h`, `delay.h`, `gic.h`, `processor.h`, `timer_test.h`, `ucall_common.h`, and `vgic.h`. It requires `kvm_supports_vgic_v3()` and, for counter offsets, `KVM_CAP_COUNTER_OFFSET`.

## Integration points
It is linked with `kvm/arch_timer.c` as a split test. The generic host file owns argument parsing and vCPU threading; this file owns arm64-specific guest code, IRQ handlers, and VM creation.

## Risks
Timer validation is timing-sensitive and depends on `timer_err_margin_us`. Wrong IRQ discovery or GIC setup causes spurious or missing interrupts. Counter-offset testing fails if the capability is absent when `-o` is used. Physical timer behavior may vary by host virtualization support.

## Test/build signals
A successful run reaches `GUEST_DONE()` for each vCPU and the generic host prints per-vCPU pass messages. Skips occur when VGICv3 support is unavailable.
