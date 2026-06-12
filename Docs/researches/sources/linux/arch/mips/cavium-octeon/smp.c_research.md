# Research: sources/linux/arch/mips/cavium-octeon/smp.c

## Purpose
- Implements Octeon SMP bring-up, IPI delivery, CPU hotplug support, and CIU3-era mailbox handling, then registers the platform SMP operations used by generic MIPS SMP code.
- Coordinates Linux CPU numbering with Octeon core IDs and bootloader-visible core masks.

## Important APIs and Data Structures
- Boot coordination uses global variables such as `octeon_processor_boot`, `octeon_processor_sp`, `octeon_processor_gp`, and optional `octeon_processor_relocated_kernel_entry`.
- Main entry points are `octeon_setup_smp()`, `octeon_send_ipi_single()`, `play_dead()`, and hotplug helper `octeon_update_boot_vector()`.
- Two `plat_smp_ops` tables exist: one for legacy mailbox-bit hardware and one for CIU3 systems with per-mailbox interrupts.
- Mailbox dispatch relies on `mailbox_interrupt()` plus a function table mapping bit positions to scheduler, call-function, and icache-flush actions.

## Control Flow
- `octeon_setup_smp()` selects the proper `plat_smp_ops` based on CIU3 feature detection and registers it with the generic MIPS SMP layer.
- `octeon_smp_setup()` walks the bootloader core mask to build `cpu_possible_mask`, `cpu_present_mask`, and the logical/physical CPU mapping tables.
- Secondary booting writes stack/global-pointer handoff values, sets `octeon_processor_boot`, and waits for the target CPU to consume them.
- `octeon_init_secondary()` reprograms exception-base state, reruns CPU BIST checks, initializes local counters, and delegates interrupt setup to the IRQ code.
- Hotplug paths mark CPUs offline, repair IRQ affinity, update bootloader-visible available-core masks, program boot vectors, and eventually reset the core through CIU CSRs.

## Dependencies
- Depends on Linux SMP, CPU hotplug, and interrupt frameworks plus Octeon-specific bootloader structures from `octeon_boot.h`.
- Integrates directly with interrupt code in `octeon-irq.c`, especially mailbox allocation, CIU3 mailbox sending, and secondary interrupt setup.

## Integration Points
- Provides the architecture-side implementation behind generic SMP calls such as sending IPIs, booting secondaries, and finalizing online CPUs.
- Uses bootloader handoff structures so CPU hotplug remains visible to firmware and simple-executive style environments.
- `plat_post_relocation()` supports relocatable kernels by updating the entry point seen by secondaries.

## Risks
- Secondary boot relies on shared globals and polling loops; if a target core never consumes the handoff state, boot stalls with a timeout.
- Hotplug logic writes directly into bootloader-managed masks and vectors, so firmware ABI drift can break offlining or rebooting secondary CPUs.
- Legacy and CIU3 IPI paths differ materially; regressions can hide in one generation while the other still boots.

## Test/Build Signals
- Key runtime signals are successful secondary CPU boot logs, working reschedule/call-function IPIs, and CPU hotplug state transitions.
- `late_initcall(register_cavium_notifier)` shows that hotplug boot-vector registration happens after early boot, so hotplug coverage needs post-init validation.
