# Research: sources/linux/arch/mips/cavium-octeon/octeon-irq.c

## Purpose
- Implements the Octeon interrupt architecture glue for multiple hardware generations: legacy CIU, CIU2, CIU3, GPIO-backed interrupts, mailbox/IPI delivery, and CIB block interrupts.
- Bridges Linux generic IRQ core code to Cavium CSR-backed controllers and installs the platform dispatch path used from `plat_irq_dispatch()`.

## Important APIs and Data Structures
- `struct octeon_ciu_chip_data` stores per-interrupt routing state such as CIU line/bit, GPIO line, CIU3 interrupt source number, NUMA node, and the last CPU chosen for affinity rotation.
- `struct octeon_core_chip_data` tracks enable state for MIPS core interrupt lines and synchronizes global on/off transitions with a mutex.
- `struct octeon_ciu3_info` holds per-node CIU3 base address plus up to 256 interrupt domains, one per major block encoded in the high bits of `intsn`.
- Core entry points include `arch_init_irq()`, `plat_irq_dispatch()`, `octeon_irq_set_ip4_handler()`, `octeon_ciu3_mbox_send()`, and `octeon_irq_get_block_domain()`.
- Linux IRQ integration relies on `irq_chip`, `irq_domain_ops`, `generic_handle_domain_irq()`, `irq_set_chip_and_handler()`, `irq_alloc_descs_from()`, and `of_irq_init()`.

## Control Flow
- Boot-time setup starts in `arch_init_irq()`, which narrows default affinity to the boot CPU on SMP systems and invokes `of_irq_init()` with a compatibility table mapping DT nodes to CIU/CIU2/CIU3/CIB init routines.
- Each init routine builds domains, maps hardware numbers to virtual IRQs, selects chip/handler pairs, initializes CSR enable state, and installs per-CPU dispatch helpers for IP2/IP3/IP4.
- Runtime dispatch loops inside `plat_irq_dispatch()`, re-reading cause/status until no interrupt-pending bits remain; it then calls the active IP2/IP3/IP4 handlers or falls back to CPU IRQ numbers.
- CIU/CIU2 handlers read summary registers, find the highest pending bit or mapped domain IRQ, and hand work to generic IRQ handlers; CIU3 resolves an `intsn` to a major-block domain before dispatch.
- Mailbox handling is generation-specific: older chips use grouped mailbox bits, while CIU3 uses one interrupt source per mailbox and configures per-core IDT entries.

## Dependencies
- Depends on Linux OF/IRQ infrastructure (`of_irq.h`, `irqdomain.h`, `interrupt.h`, `smp.h`) and on Cavium CSR definitions from `cvmx-ciu2-defs.h` and `cvmx-ciu3-defs.h`.
- Relies on Octeon platform helpers such as `cvmx_get_core_num()`, `cvmx_write_csr()`, `cvmx_read_csr()`, node/core mapping helpers, and the SMP bring-up code in `smp.c`.

## Integration Points
- Directly supports `smp.c` through mailbox/IPI IRQ allocation and `octeon_ciu3_mbox_send()`.
- Couples with device tree interrupt-controller nodes through `ciu_types[]` and multiple `irq_domain_ops` implementations.
- Exports `octeon_irq_get_block_domain()` for other Octeon code that needs a CIU3 block domain.
- Uses CPU hotplug hooks (`irq_cpu_online`, `irq_cpu_offline`, `octeon_fixup_irqs()`) to rebalance affinity and reprogram per-CPU enables.

## Risks
- The file multiplexes several controller generations in one translation unit, so subtle generation checks can misroute interrupts if feature detection or DT compatibles are wrong.
- Per-CPU mirror registers and affinity rotation depend on lock ordering and write visibility; missed barriers could desynchronize software mirrors from hardware state.
- CIU3 domain selection is keyed by interrupt major block; wrong `intsn` translation can silently deliver to the wrong domain or disable an interrupt as "spurious."
- CIB probing has several early-return paths after partial setup; failure handling is mostly log-and-return rather than transactional cleanup.

## Test/Build Signals
- Built as architecture code rather than a module and reached through `arch_init_irq()` during MIPS boot.
- Uses many `__init` entry points, `EXPORT_SYMBOL`, and hotplug-specific code paths, indicating both early boot and runtime use.
- Presence of multiple DT-compatible init functions is a signal that build/runtime validation should include DT boot on CIU, CIU2, CIU3, and CIB systems plus SMP IPI traffic.
