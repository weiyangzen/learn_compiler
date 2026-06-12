# Research: sources/linux/drivers/infiniband/hw/irdma/irdma.h

## Purpose
`irdma.h` is a shared hardware-definition header for the IRDMA subset. It defines common register enum indexes, register bitfields, mask/shift table indexes, generation identifiers, multicast group context data, user-kernel hardware attributes, and declarations for generation-specific hardware initialization.

## Important APIs/Data Structures
- `enum irdma_registers` defines the positional register table contract used by `i40iw_hw.c` and `icrdma_hw.c`.
- `enum irdma_shifts` and `enum irdma_masks` define indexes for CQP/HMC field tables.
- `enum irdma_vers` identifies supported hardware generations.
- `struct irdma_uk_attrs` and `struct irdma_hw_attrs` store capability limits and feature flags consumed by common hardware and verbs paths.
- `struct irdma_mcast_grp_info` and `struct irdma_mcast_grp_ctx_entry_info` describe multicast group context state.

## Control Flow
The header has no executable control flow. Its enums and bit macros are used by hardware-specific files to populate `struct irdma_sc_dev`, and by HMC/CQP code to build register commands and decode status.

## Dependencies
The file depends on Linux bit macros such as `GENMASK`, `GENMASK_ULL`, and `BIT`. Function declarations reference `struct irdma_sc_dev` and `struct irdma_hw`, which are defined through the broader driver headers.

## Integration Points
`i40iw_hw.c`, `icrdma_hw.c`, and `ig3rdma_hw.c` all consume this shared vocabulary. `hmc.c` uses HMC register field masks for SD programming and PD invalidation. `main.h` and `hw.c` consume `struct irdma_hw_attrs` to size queues, HMC objects, PBLE resources, and device capabilities.

## Risks
The enum ordering is an ABI within the driver: register arrays and mask/shift arrays must match it exactly. Hardware capability fields are broad and reused in many paths; incorrect initialization can overrun queues, advertise unsupported features, or mis-size HMC resources.

## Test/Build Signals
Build signals include missing bit macros or declaration conflicts. Runtime signals include generation-specific hardware init correctly filling attributes, CQP status decoding, HMC register programming, multicast context creation, and feature/capability exposure through registered RDMA devices.
