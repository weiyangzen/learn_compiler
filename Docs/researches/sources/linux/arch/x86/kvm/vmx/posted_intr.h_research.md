# Research: sources/linux/arch/x86/kvm/vmx/posted_intr.h

## Purpose
Declares the VMX posted-interrupt interface used by VMX and TDX runtime code, and provides a helper to find the highest pending vector in a posted-interrupt request bitmap.

## Important APIs/Data Structures
- `vmx_vcpu_pi_load()`, `vmx_vcpu_pi_put()`: vCPU scheduling hooks.
- `pi_wakeup_handler()`, `pi_init_cpu()`: per-CPU wakeup-vector support.
- `pi_apicv_pre_state_restore()`, `pi_has_pending_interrupt()`: state inspection/reset helpers.
- `vmx_pi_update_irte()`, `vmx_pi_start_bypass()`: VT-d/irqfd integration hooks.
- `pi_find_highest_vector()`: inline helper scanning `struct pi_desc::pir`.

## Control Flow
- The header itself does not own control flow; it defines the interface surface for scheduling, wakeup, APICv state restore, and IRQ remapping operations.
- `pi_find_highest_vector()` is the only logic here, using `find_last_bit()` over the 256-bit PIR bitmap.

## Dependencies
- `linux/bitmap.h`, `linux/find.h`, `linux/kvm_host.h`, and `asm/posted_intr.h`.

## Integration Points
- Included by VMX core, APICv code, and TDX code that needs posted-interrupt wakeup semantics.
- `pi_find_highest_vector()` is a utility for consumers that need to prioritize pending posted interrupts.

## Risks
- The API assumes callers understand whether APICv, VT-d PI, or TDX restrictions apply; misuse would be semantic rather than compile-time visible.
- The highest-vector helper assumes the PIR bitmap layout from `struct pi_desc`.

## Test/Build Signals
- Build-time signal is straightforward header compatibility with `struct pi_desc`.
- Runtime validation occurs through APICv/interrupt delivery tests rather than direct header-only tests.
