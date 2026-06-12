# Research: sources/linux/arch/alpha/kernel/sys_wildfire.c

## Purpose
Implements Alpha `Wildfire` board support. It sets up large-scale interrupt state across QBB/PCA topology, decodes runtime device interrupts, and maps PCI IRQs for this multi-component platform.

## Important APIs/Data Structures
- `struct alpha_machine_vector wildfire_mv`.
- IRQ helpers: `wildfire_update_irq_hw`, `wildfire_init_irq_hw`, `wildfire_enable_irq`, `wildfire_disable_irq`, `wildfire_mask_and_ack_irq`, `wildfire_init_irq_per_pca`, `wildfire_init_irq`, `wildfire_device_interrupt`.
- PCI hook: `wildfire_map_irq`.
- Global `doing_init_irq_hw`: guards initialization-time register programming.

## Control Flow
Boot runs `wildfire_init_irq`, which first initializes global interrupt hardware, then iterates per-QBB and per-PCA setup through `wildfire_init_irq_per_pca`. Runtime interrupts enter `wildfire_device_interrupt`, which decodes the platform vector into the appropriate Linux IRQ. PCI bus probing uses `wildfire_map_irq`, which offsets per-slot IRQs by hose/QBB/PCA numbering to create globally unique IRQ values.

## Dependencies
- Linux PCI/kernel headers and Alpha Wildfire I/O/machine-check support.
- Shared hooks: `wildfire_machine_check`, `wildfire_init_arch`, `wildfire_kill_arch`, `common_init_rtc`, `common_init_pci`, and `common_swizzle`.
- Platform topology information embedded in hose indices and Wildfire constants.

## Integration Points
- Machine-vector registration via `wildfire_mv` and `ALIAS_MV(wildfire)`.
- IRQ core uses the Wildfire-specific mask/ack behavior.
- PCI subsystem depends on the map hook's IRQ offset scheme.

## Risks
- The platform uses compound IRQ numbering derived from topology fields; any arithmetic mismatch will break only some hoses or PCAs.
- Initialization is stateful and guarded by `doing_init_irq_hw`, so reentrancy/order issues could be subtle.
- Multi-node hardware makes automated regression coverage unlikely.

## Test/Build Signals
- Build requires Wildfire platform support.
- Runtime validation is successful interrupt setup across all PCAs and correct PCI IRQ routing on Wildfire hardware.
