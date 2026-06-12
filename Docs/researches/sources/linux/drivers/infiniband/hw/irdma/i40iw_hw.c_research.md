# Research: sources/linux/drivers/infiniband/hw/irdma/i40iw_hw.c

## Purpose
`i40iw_hw.c` adapts the common IRDMA core to generation 1 i40e/iWARP hardware. It supplies register offsets, stat register offsets, field masks/shifts, interrupt operations, hardware stats mapping, and generation-specific hardware attribute limits.

## Important APIs/Data Structures
- `i40iw_init_hw()` is the public initializer for a gen1 `struct irdma_sc_dev`.
- Static arrays `i40iw_regs`, `i40iw_stat_offsets`, `i40iw_masks`, and `i40iw_shifts` populate `dev->hw_regs`, `dev->hw_stats_regs`, `dev->hw_masks`, and `dev->hw_shifts`.
- `i40iw_irq_ops` provides `irdma_cfg_aeq`, `i40iw_config_ceq`, `i40iw_disable_irq`, and `i40iw_ena_irq`.
- `i40iw_hw_stat_map` maps common stat indexes to gen1 hardware stat offsets and widths.

## Control Flow
`i40iw_init_hw()` iterates the register table and converts offsets into MMIO pointers rooted at `dev->hw->hw_addr`, except for the doorbell offset entry. It then copies stat offsets, VF FPM limits, masks, and shifts, installs doorbell pointers, IRQ ops, stats map, and gen1 capability limits.

Interrupt enable/disable uses gen1's vector numbering offset (`idx - 1`). CEQ configuration programs the linked-list register, dynamic control register, and CEQ control register with queue type, vector index, interrupt moderation index, and cause enable state.

## Dependencies
This file includes `osdep.h`, `type.h`, `i40iw_hw.h`, and `protos.h`. It uses common bit macros from `irdma.h` through headers and low-level `wr32()` writes. `irdma_cfg_aeq()` is supplied by shared code outside this file but is selected through the IRQ ops table.

## Integration Points
`i40iw_if.c` sets `rf->rdma_ver` and `rf->sc_dev.hw_attrs.uk_attrs.hw_rev` to gen1 before common initialization calls into the shared device init path that selects this hardware setup. `hw.c` consumes the resulting doorbell pointers, IRQ ops, and hardware limits during queue and interrupt setup.

## Risks
Register indexing uses common enum positions, so `i40iw_regs` must stay aligned with `enum irdma_registers`. Gen1 vector programming subtracts one from the MSI-X index in several places; an incorrect index can program or mask the wrong interrupt. Capability constants constrain queue sizes and HMC sizing, so stale values can over-advertise hardware.

## Test/Build Signals
Compile signals include missing i40e register macros and mask/shift enum mismatches. Runtime signals include gen1 probe success, CEQ/AEQ interrupt delivery, CQP doorbell operation, and sane statistics reads through the mapped stat offsets.
