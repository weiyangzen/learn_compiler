# Research: sources/linux/arch/mips/lantiq/irq.c

## Purpose
- Implements the Lantiq interrupt-controller backend, including ICU interrupt masking/acking, optional XWAY EIU external interrupts, irqdomain mapping, chained dispatch, and perfcount IRQ exposure.

## Important APIs/Data Structures
- Global controller state includes `ltq_icu_membase[]`, `ltq_eiu_membase`, `ltq_domain`, `ltq_eiu_irq[]`, `exin_avail`, and `ltq_perfcount_irq`.
- Core chip methods are `ltq_enable_irq()`, `ltq_disable_irq()`, `ltq_ack_irq()`, `ltq_mask_and_ack_irq()`, `ltq_eiu_settype()`, `ltq_startup_eiu_irq()`, and `ltq_shutdown_eiu_irq()`.
- `icu_of_init()` performs DT-driven initialization, `ltq_hw_irq_handler()` is the chained dispatcher, and `arch_init_irq()` kicks the irqchip framework.
- Exported helpers include `ltq_eiu_get_irq()` and `get_c0_perfcount_int()`.

## Control Flow
- Initialization maps each per-CPU ICU region from DT, disables and clears all interrupt state, installs CPU IRQ handlers, creates a linear irqdomain, and optionally maps the external EIU block for XWAY boards.
- Per-IRQ enable/disable operations compute the ICU module and bit position from the hardware IRQ number and update each CPU's IER/ISR registers under raw spinlocks.
- The chained hardware handler reads the active bitset for the CPU/module, trusts only the highest set bit because of a documented silicon bug, and forwards the result through `generic_handle_domain_irq()`.
- If an interrupt corresponds to the EBU deadlock-prone path, it performs the extra EBU acknowledge write before returning.

## Dependencies
- Depends on generic Linux irqchip, irqdomain, OF IRQ, and MIPS CPU IRQ support.
- Uses Lantiq MMIO and EBU helpers from `lantiq_soc.h` and interrupt numbering from the local `irq.h` header.

## Integration Points
- Provides the architecture-level IRQ initialization path for all Lantiq MIPS systems.
- Supplies hardware IRQ mappings consumed by drivers, including optional external-interrupt routing and the perfcount interrupt exposed to OProfile/perf support.

## Risks
- A bad mapping or affinity update here breaks the whole platform's interrupt delivery, not a single driver.
- The code has explicit silicon workarounds and special-case EBU acknowledgement; removing or misapplying them can create interrupt storms or deadlocks.

## Test/Build Signals
- Build and runtime signals include successful `IRQCHIP_DECLARE(lantiq_icu, ...)` registration and clean boot through `arch_init_irq()`.
- Correct device interrupt delivery, EIU trigger-type behavior, and working perfcount IRQ routing are the practical validation points.
