# Research: sources/linux/arch/parisc/kernel/irq.c

## Purpose
`irq.c` implements PA-RISC external interrupt masking/acking, virtual IRQ allocation for transaction-based devices, `/proc/interrupts` reporting, IRQ-stack management, and the main CPU interrupt dispatch path.

## Important APIs/data structures
- `cpu_eiem`: global interrupt-enable mask mirrored into hardware EIEM.
- `local_ack_eiem` (per-CPU): temporarily suppresses reentry for an IRQ between `ack` and `eoi`.
- `cpu_interrupt_type`: the PA-RISC CPU `irq_chip` with mask/unmask/ack/eoi methods.
- IRQ allocation/mapping helpers:
  - `cpu_claim_irq()`
  - `txn_claim_irq()`
  - `txn_alloc_irq()`
  - `txn_affinity_addr()`
  - `txn_alloc_addr()`
  - `txn_alloc_data()`
- Dispatch/runtime helpers:
  - `do_cpu_irq_mask()`
  - `stack_overflow_check()`
  - `execute_on_irq_stack()`
  - `init_IRQ()`

## Control flow
- IRQ setup:
  - `claim_cpu_irqs()` assigns `cpu_interrupt_type` to all CPU IRQs and registers timer/IPI handlers.
  - `init_IRQ()` clears pending EIRR bits, initializes `cpu_eiem`, and programs hardware EIEM.
- Runtime masking:
  - `cpu_mask_irq()` clears an EIEM bit globally.
  - `cpu_unmask_irq()` sets it and sends a NOP IPI so other CPUs refresh hardware EIEM.
  - `cpu_ack_irq()` clears the per-CPU ack bit, updates hardware EIEM, then acknowledges the interrupt in control register 23.
  - `cpu_eoi_irq()` restores the per-CPU ack bit and reenables the interrupt.
- Main interrupt entry `do_cpu_irq_mask()`:
  - saves `irq_regs`, disables local IRQs, enters RCU irq context
  - reads pending EIRR masked by `cpu_eiem` and `local_ack_eiem`
  - converts the highest-priority set bit to a Linux IRQ with `eirr_to_irq()`
  - drops spurious interrupts with no action
  - on SMP, may redirect per-CPU IRQs to the configured target CPU
  - performs stack-overflow checks
  - dispatches `generic_handle_irq()` directly or on the IRQ stack
  - restores EIEM if nothing was handled and exits irq context
- `show_interrupts()` and `arch_show_interrupts()` format per-IRQ and arch-specific counters for `/proc/interrupts`.

## Dependencies
- Generic IRQ core, per-CPU stats, and SMP helpers.
- PA-RISC control-register accessors `set_eiem()`, `mfctl(23)`, `mtctl(...,23)`.
- Optional IRQ stack and softirq-on-own-stack support from `asm/softirq_stack.h`.
- `per_cpu(cpu_data, cpu)` for transaction interrupt routing addresses.

## Integration points
- Device interrupt controllers can call `cpu_claim_irq()` to attach their own `irq_chip`/handler to a CPU IRQ.
- IOSAPIC/MSI-like users consume `txn_alloc_irq()`, `txn_alloc_addr()`, and `txn_alloc_data()` to program device-side interrupt routing.
- Entry assembly funnels external interrupts into `do_cpu_irq_mask()`.
- `/proc/interrupts` uses the reporting functions defined here.

## Risks
- Global `cpu_eiem` and per-CPU `local_ack_eiem` must stay coherent; mistakes can leave interrupts stuck masked or spuriously reenabled.
- IRQ redirection on SMP depends on correct affinity masks and processor HPA routing.
- Stack-overflow checking is diagnostic but can panic the machine; false positives or corrupted `pt_regs` would be disruptive.
- IRQ-stack locking handles recursion manually; bugs there could corrupt the shared per-CPU interrupt stack.

## Test/build signals
- Runtime signals include working timer/IPI delivery, correct `/proc/interrupts` output, and successful device IRQ routing.
- Config-dependent paths: `CONFIG_SMP`, `CONFIG_IRQSTACKS`, `CONFIG_SOFTIRQ_ON_OWN_STACK`, `CONFIG_DEBUG_STACKOVERFLOW`.
- The file has strong built-in observability through stats and emergency stack-overflow logging.
