# Research: sources/linux/arch/alpha/kernel/sys_rawhide.c

## Purpose
Supplies Alpha `Rawhide` support on top of the MCPCIA core. Its main responsibilities are interrupt register programming, mask/ack behavior, SRM interrupt decoding, and PCI IRQ mapping.

## Important APIs/Data Structures
- `struct alpha_machine_vector rawhide_mv`: platform descriptor.
- IRQ routines: `rawhide_update_irq_hw`, `rawhide_enable_irq`, `rawhide_disable_irq`, `rawhide_mask_and_ack_irq`, `rawhide_srm_device_interrupt`, `rawhide_init_irq`.
- PCI hook: `rawhide_map_irq`.

## Control Flow
Boot selects `rawhide_mv` and runs `rawhide_init_irq`, which initializes interrupt masks and installs the IRQ chip behavior. Runtime interrupts, especially in SRM mode, are decoded by `rawhide_srm_device_interrupt`, which interprets bridge/vector information and dispatches Linux IRQs. PCI probing later calls `rawhide_map_irq` to translate device location into platform IRQ lines.

## Dependencies
- Linux PCI/kernel headers and Alpha MCPCIA support from `asm/core_mcpcia.h`.
- Shared functions referenced by the vector: `mcpcia_init_arch`, `mcpcia_machine_check`, `common_init_rtc`, `common_init_pci`, and `common_swizzle`.
- Generic IRQ infrastructure for mask/ack hooks.

## Integration Points
- Installed through `rawhide_mv` and `ALIAS_MV(rawhide)`.
- IRQ core invokes the mask/ack callbacks.
- PCI setup uses the board-specific IRQ mapping hook.

## Risks
- The file is heavily tied to SRM interrupt vector interpretation; mistakes there cause lost or misdirected interrupts.
- `rawhide_mask_and_ack_irq` has to match hardware semantics exactly, so regressions may only appear under interrupt load.
- No shutdown hook is provided, so teardown behavior depends entirely on shared infrastructure.

## Test/Build Signals
- Build requires MCPCIA support symbols.
- Runtime indicators are stable Rawhide boot, functional SRM interrupt delivery, and correct IRQ assignment during PCI scan.
