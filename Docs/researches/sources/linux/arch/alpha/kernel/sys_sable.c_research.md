# Research: sources/linux/arch/alpha/kernel/sys_sable.c

## Purpose
Implements Alpha `Sable/Gamma` support, with special focus on the Lynx interrupt controller swizzle layer. It provides custom IRQ mask/ack handling, SRM interrupt decoding, PCI routing, and machine-vector registration on top of the T2 platform.

## Important APIs/Data Structures
- `irq_swizzle_t` and `sable_lynx_irq_swizzle`: per-platform mapping state between hardware mask bits and Linux IRQs.
- IRQ helpers: `sable_update_irq_hw`, `sable_ack_irq_hw`, `sable_init_irq`, `sable_lynx_enable_irq`, `sable_lynx_disable_irq`, `sable_lynx_mask_and_ack_irq`, `sable_lynx_srm_device_interrupt`, `sable_lynx_init_irq`.
- PCI hook: `sable_map_irq`.
- `struct alpha_machine_vector sable_gamma_mv`.

## Control Flow
`sable_init_irq` seeds the Lynx swizzle state and calls `sable_lynx_init_irq` with the platform IRQ count. Runtime IRQ operations consult `sable_lynx_irq_swizzle` to convert Linux IRQ numbers to hardware mask bits before updating or acknowledging the controller. In SRM mode, `sable_lynx_srm_device_interrupt` decodes the incoming vector, converts mask bits back to Linux IRQs, and dispatches them. PCI probing uses `sable_map_irq`, and `sable_lynx_init_pci` chains into generic PCI setup.

## Dependencies
- Linux PCI/kernel headers and Alpha T2 support from `asm/core_t2.h`.
- Shared hooks: `t2_machine_check`, `t2_init_arch`, `t2_kill_arch`, `common_init_rtc`, `common_init_pci`, and `common_swizzle`.
- Generic IRQ core for the per-IRQ chip operations.

## Integration Points
- The machine vector exports `sable_gamma_mv` through `ALIAS_MV(sable_gamma)`.
- PCI and IRQ subsystems both depend on the Lynx swizzle data structure maintained here.

## Risks
- The bidirectional `irq_to_mask`/`mask_to_irq` translation state is a central correctness point; corruption there would affect all interrupts.
- SRM handling is the only installed interrupt-dispatch path in the machine vector, so firmware assumptions are baked into runtime behavior.
- This file mixes platform-global routing policy with interrupt-controller mechanics, making partial refactors risky.

## Test/Build Signals
- Build requires T2 platform support.
- Runtime indicators are correct mask/ack behavior, proper SRM interrupt decoding, and correct PCI IRQ assignment on Sable/Gamma systems.
