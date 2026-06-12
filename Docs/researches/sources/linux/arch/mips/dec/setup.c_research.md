# Research: sources/linux/arch/mips/dec/setup.c

## Purpose
- Central DEC machine setup file that installs bus-error handling, reserves firmware memory, chooses per-machine IRQ routing tables, initializes controller-specific IRQ chips, and registers special interrupts such as FPU, cascade, bus error, and HALT.

## Important APIs and Data Structures
- Global machine resources include `dec_kn_slot_base`, `dec_kn_slot_size`, `dec_tc_bus`, `ioasic_base`, `dec_interrupt[]`, `cpu_mask_nr_tbl`, and `asic_mask_nr_tbl`.
- `dec_be_init()` selects the bus-error exception/interrupt implementation by `mips_machtype`.
- Per-machine helpers `dec_init_kn01()`, `dec_init_kn230()`, `dec_init_kn02()`, `dec_init_kn02ba()`, `dec_init_kn02ca()`, and `dec_init_kn03()` populate routing/priorities and initialize local IRQ controllers.
- Main entry points are `plat_mem_setup()`, `arch_init_irq()`, and `dec_irq_dispatch()`.

## Control Flow
- `plat_mem_setup()` installs machine restart/halt hooks, configures write-buffer flush handling, reserves firmware working memory, and defers bus-error initialization through `board_be_init`.
- `arch_init_irq()` switches on `mips_machtype`, calls the relevant machine initializer, removes unused FPU/HALT mappings for CPUs that do not need them, and then requests placeholder or real handlers for FPU, cascade, bus error, and HALT IRQs.
- Per-machine initializers fill `dec_interrupt` and the two priority tables, then call either `mips_cpu_irq_init()`, `init_kn02_irqs()`, or `init_ioasic_irqs()` depending on controller topology.

## Dependencies
- Depends on machine identification having already set `mips_machtype`, slot bases, and IOASIC presence.
- Integrates with bus-error files, controller-specific IRQ helpers, write-buffer flush setup, and low-level assembly dispatch.

## Integration Points
- Drives nearly every other DEC file by selecting which handlers and tables are active.
- Exports globals consumed by RTC registration, TURBOchannel code, PROM code, and assembly dispatch.

## Risks
- The correctness of the whole DEC interrupt stack depends on the per-machine tables matching actual board wiring.
- Unsupported machine types intentionally panic in `arch_init_irq()`, so new platforms require explicit setup logic here.

## Test/Build Signals
- Signals include correct IRQ numbering in runtime logs, successful special IRQ requests, and proper behavior across all supported DEC board classes.
