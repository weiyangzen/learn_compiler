# Research: sources/linux/arch/mips/sibyte/sb1250/irq.c

## Purpose
Implements low-level interrupt setup and dispatch for the platform described by `sources/linux/arch/mips/sibyte/sb1250/irq.c`, including mask/unmask policy and routing into generic Linux IRQ handlers.

## Important APIs/Data Structures
- function `sb1250_mask_irq()` calling `raw_spin_lock_irqsave, ____raw_readq, IOADDR`
- function `sb1250_unmask_irq()` calling `raw_spin_lock_irqsave, ____raw_readq, IOADDR`
- function `sb1250_set_affinity()` calling `cpumask_first_and, cpu_logical_map, raw_spin_lock_irqsave`
- function `disable_sb1250_irq()` calling `sb1250_mask_irq`
- function `enable_sb1250_irq()` calling `sb1250_unmask_irq`
- function `ack_sb1250_irq()` calling `CPUs, __raw_readq, IOADDR`
- function `init_sb1250_irqs()` calling `irq_set_chip_and_handler`
- function `arch_init_irq()` calling `__raw_writeq, IOADDR, A_IMR_REGISTER`
- macro `IMR_IP2_VAL`
- macro `IMR_IP3_VAL`

## Control Flow
- Top-level execution visible in this file follows the function order: `sb1250_mask_irq()` -> `raw_spin_lock_irqsave, ____raw_readq, IOADDR, A_IMR_MAPPER`; `sb1250_unmask_irq()` -> `raw_spin_lock_irqsave, ____raw_readq, IOADDR, A_IMR_MAPPER`; `sb1250_set_affinity()` -> `cpumask_first_and, cpu_logical_map, raw_spin_lock_irqsave, IMR`; `disable_sb1250_irq()` -> `sb1250_mask_irq`; `enable_sb1250_irq()` -> `sb1250_unmask_irq`; `ack_sb1250_irq()` -> `CPUs, __raw_readq, IOADDR, A_IMR_REGISTER`; `init_sb1250_irqs()` -> `irq_set_chip_and_handler`.
- Interrupt dispatch terminates in `plat_irq_dispatch`, so masking, pending-bit decoding, and CPU IRQ routing in this file are on the hot path for every delivered platform interrupt.

## Dependencies
- Included headers: `linux/kernel.h`, `linux/init.h`, `linux/linkage.h`, `linux/interrupt.h`, `linux/spinlock.h`, `linux/smp.h`, `linux/mm.h`, `linux/kernel_stat.h`, `asm/errno.h`, `asm/signal.h`.
- Externally supplied symbols referenced directly here include `unsigned long ldt_eoi_space`, `void sb1250_mailbox_interrupt(void)`.
- Subsystem dependencies are visible through calls such as `__raw_readq`, `__raw_writeq`, `irq_set_chip_and_handler`.

## Integration Points
- Binds hardware IRQ lines to Linux irq_chip/handler pairs.

## Risks
- The code is tightly coupled to fixed hardware register layouts or address maps, so silent platform drift can break it without type-system protection.
- IRQ code here is latency-sensitive and easy to deadlock or misroute if mask/ack ordering or CPU affinity assumptions change.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
