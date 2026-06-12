# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_cq.h

## Purpose
This header defines the generic vNIC completion queue MMIO layout, software state, traversal helpers, and public CQ lifecycle API.

## Important APIs/Data Structures
- `struct vnic_cq_ctrl` maps CQ control registers.
- `struct vnic_cq` stores resource index, vNIC pointer, descriptor ring, color/index state, interrupt offset, and adaptive RX coalescing counters.
- `vnic_cq_to_clean()` and `vnic_cq_inc_to_clean()` locate and advance completion descriptors.
- Public APIs allocate, initialize, clean, and free CQs.

## Control Flow
CQ users repeatedly inspect `vnic_cq_to_clean()`, compare descriptor color to `last_color`, then call `vnic_cq_inc_to_clean()`. When the index wraps, `last_color` toggles so hardware-owned versus software-owned descriptors can be distinguished.

## Dependencies
Includes `cq_desc.h` for generic completion descriptors and `vnic_dev.h` for descriptor ring state.

## Integration Points
Shared by ENIC RX/TX completion service and resource initialization. Interrupt offsets programmed here must correspond to vNIC interrupt resources.

## Risks
Color toggling is a core ring invariant; mismatched initialization or missed increments can either stop completions or reread stale entries. The struct also carries adaptive coalescing state, so unrelated CQ changes may affect RX interrupt tuning.

## Test/Build Signals
Compile coverage from CQ implementation and ENIC service paths. Runtime completion progress and ring wrap behavior validate it.
