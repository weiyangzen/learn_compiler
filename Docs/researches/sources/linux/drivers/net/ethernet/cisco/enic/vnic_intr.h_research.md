# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_intr.h

## Purpose
This header defines the vNIC interrupt control MMIO layout and inline helpers for masking, unmasking, credit return, and legacy PBA reads.

## Important APIs/Data Structures
- `struct vnic_intr_ctrl` maps coalescing, mask, credits, and credit-return registers.
- `struct vnic_intr` holds index, vNIC pointer, and MMIO control pointer.
- Inline helpers include `vnic_intr_mask()`, `vnic_intr_unmask()`, `vnic_intr_return_credits()`, `vnic_intr_return_all_credits()`, and `vnic_intr_legacy_pba()`.
- Timer type constants distinguish absolute and quiet coalescing modes.

## Control Flow
Interrupt handlers can return credits with optional unmask and timer reset bits packed into one write. Mask/unmask are direct MMIO writes, while legacy PBA reads observe pending bits without clearing them.

## Dependencies
Includes PCI and `vnic_dev.h` for device context and MMIO helpers.

## Integration Points
Used by ENIC interrupt setup and handlers for all interrupt modes. CQ initialization points completions at these interrupt resources by offset.

## Risks
Credit return packing uses fixed bit positions; changing them would break interrupt rearming. Incorrect masking can deadlock NAPI or flood the CPU.

## Test/Build Signals
Compilation of interrupt code validates the layout. Runtime interrupt counts and NAPI progress validate credit/mask behavior.
