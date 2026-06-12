# Research: sources/linux/drivers/infiniband/hw/irdma/ig3rdma_hw.h

## Purpose
`ig3rdma_hw.h` declares generation 3 hardware constants for IDPF-backed RDMA, including PF/VF RDMA MMIO region layout, APF/AVF counts, capability limits, and public helper prototypes.

## Important APIs/Data Structures
- `IG3_PF_RDMA_REGION_OFFSET/LEN` and `IG3_VF_RDMA_REGION_OFFSET/LEN` define the primary RDMA MMIO window used by `ig3rdma_if.c`.
- `enum ig3rdma_device_caps_const` defines max WQ fragments, read SGEs, stats count, IRD/ORD, minimum WQ size, inline size, and PF/VF push-page counts.
- `ig3rdma_get_reg_addr()` resolves register offsets to MMIO pointers.
- `ig3rdma_vchnl_send_sync()` sends synchronous virtual-channel messages.

## Control Flow
The header has no executable flow. Its constants drive `ig3rdma_cfg_regions()` in `ig3rdma_if.c` and `ig3rdma_init_hw()` in `ig3rdma_hw.c`. Its function declarations connect common/shared code to gen3 register lookup and virtual-channel transport.

## Dependencies
The prototypes depend on `struct irdma_hw` and `struct irdma_sc_dev` definitions from the including driver headers. The capability constants are consumed with common IRDMA feature and hardware attribute structures.

## Integration Points
`ig3rdma_if.c` uses the region constants and implements `ig3rdma_vchnl_send_sync()`. `ig3rdma_hw.c` implements `ig3rdma_get_reg_addr()` and uses the capability constants. `irdma.h` also declares `ig3rdma_get_reg_addr()` for common code.

## Risks
Region offsets and lengths define what MMIO range is mapped; incorrect values can make all downstream register access fail or access the wrong BAR region. PF/VF push-page limits are separate and must match hardware privilege.

## Test/Build Signals
Build signals include missing forward declarations or mismatched prototypes. Runtime validation is through IDPF PF/VF probe, MMIO mapping, virtual-channel setup, and successful control hardware initialization.
