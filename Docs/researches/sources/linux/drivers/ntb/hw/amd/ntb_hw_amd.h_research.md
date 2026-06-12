# Research: sources/linux/drivers/ntb/hw/amd/ntb_hw_amd.h

## Purpose
This header defines AMD NTB register offsets, capability constants, MMIO helpers, and private device structures shared within the AMD NTB driver.

## Important APIs/Data Structures
It defines capability constants such as `AMD_DB_CNT`, `AMD_MSIX_VECTOR_CNT`, and `AMD_SPADS_CNT`; register offsets for control/status, memory-window limits/translations, doorbells, interrupts, SMU, side-info, and peer MMIO; event bit masks; link speed/width extraction macros; and fallback `read64`/`write64` helpers.

`struct ntb_dev_data` records per-device memory-window layout. `struct amd_ntb_vec` maps an interrupt vector number to an `amd_ntb_dev`. `struct amd_ntb_dev` stores the embedded `struct ntb_dev`, topology/link state, capability counts, masks, MSI-X arrays, MMIO pointers, scratchpad offsets, heartbeat work, and debugfs dentries.

## Control Flow
The header itself has no runtime control flow, but its inline 64-bit MMIO helpers read/write two 32-bit halves when native `readq`/`writeq` are unavailable. It also declares helper prototypes for side-info and link polling used in the implementation.

## Dependencies
It depends on `<linux/ntb.h>` for NTB types and `<linux/pci.h>` for PCI device types and resource integration.

## Integration Points
`ntb_hw_amd.c` consumes these definitions for all register access, interrupt handling, link polling, memory-window setup, and device allocation. The `ntb_ndev()` and `hb_ndev()` container macros connect generic NTB/work objects back to AMD private state.

## Risks
Fallback 64-bit MMIO access is split into two 32-bit operations and may not be atomic. Register offsets and bit masks must match hardware revisions. The shared structure exposes many cached hardware fields, so implementation code must keep MMIO state and cached state synchronized.

## Test/Build Signals
Compilation of `ntb_hw_amd.c` validates macro and structure use. Runtime validation indirectly covers register offsets through successful link detection, doorbells, scratchpads, memory-window programming, and debugfs register dumps.
