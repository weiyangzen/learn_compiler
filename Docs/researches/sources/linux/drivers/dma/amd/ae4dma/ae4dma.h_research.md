# Research: sources/linux/drivers/dma/amd/ae4dma/ae4dma.h

## Purpose
`ae4dma.h` defines the AE4DMA internal ABI shared between the AE4-specific core, PCI transport, and the PTDMA dmaengine adaptation layer.

## Important APIs/Data Structures
- Hardware limits and register offsets:
  - `MAX_AE4_HW_QUEUES`
  - queue index/base/interrupt offsets such as `AE4_RD_IDX_OFF`, `AE4_WR_IDX_OFF`, `AE4_INTR_STS_OFF`
  - `AE4_DMA_VERSION`, `AE4_DESC_COMPLETED`, `AE4_TIME_OUT`
- Core types:
  - `struct ae4_msix`
  - `struct ae4_cmd_queue`
  - `struct ae4dma_desc`
  - `struct ae4_device`
- Exported function declarations:
  - `ae4_core_init()`
  - `ae4_destroy_work()`
  - `ae4_check_status_error()`

## Control Flow
- This header does not execute logic, but it encodes the queue model used everywhere else:
  - `ae4_device` embeds a `pt_device`,
  - each `ae4_cmd_queue` embeds a `pt_cmd_queue`,
  - descriptor words are split into AE4-specific bitfield/word unions,
  - per-queue state tracks pending commands, waitqueues, completions, and queue indices.

## Dependencies
- PTDMA header inclusion is central; AE4 is structurally layered on PTDMA.
- `virt-dma` is included because dmaengine-side channel types rely on it downstream.

## Integration Points
- `ptdma-dmaengine.c` reads AE4 descriptor status through these definitions.
- `ptdma-debugfs.c` branches on `AE4_DMA_VERSION`.
- `ae4dma-dev.c` and `ae4dma-pci.c` share all lifecycle-visible types through this header.

## Risks
- The source/destination high/low field naming in `struct ae4dma_desc` is easy to misuse because the AE4 path writes address halves in a non-obvious order in `ptdma-dmaengine.c`.
- Shared queue structures combine PTDMA and AE4 semantics, so layout changes ripple widely.

## Test/Build Signals
- This header is a compile-time contract.
- Any mismatch would surface as build failures or as runtime queue register/descriptor corruption in AE4-backed PTDMA operation.
