# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/falcon/fw.c

## Purpose
- Implements Falcon firmware construction, signature selection, patching, loading, booting, and teardown for RAM-backed and DMA-backed firmware images.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_falcon_fw_patch`, `nvkm_falcon_fw_dtor_sigs`, `nvkm_falcon_fw_boot`, `nvkm_falcon_fw_oneinit`, `nvkm_falcon_fw_dtor`, `nvkm_falcon_fw_sign`, `nvkm_falcon_fw_ctor`, `nvkm_falcon_fw_ctor_hs`, `nvkm_falcon_fw_ctor_hs_v2`.
- Important tables/data include `nvkm_falcon_fw_dma`, `nvkm_falcon_fw`.

## Control Flow
- Firmware constructors parse descriptors, allocate firmware storage, record signatures, and prepare boot metadata.
- Boot flow calls optional reset/setup/load hooks, starts firmware, checks mailbox values, and tears down temporary mappings.

## Dependencies
- Includes `priv.h`, `core/memory.h`, `subdev/mmu.h`, `nvfw/fw.h`, `nvfw/hs.h`.
- Relies on NVKM core/device/subdev helpers, firmware blobs, and Falcon register/queue abstractions visible through the included headers.

## Integration Points
- Shared by SEC2, ACR high-secure firmware loading, and other falcon-backed engines that need memory transfer, reset, firmware boot, or queue services.
- The callback tables in chip files are installed into engine/subdev-specific Falcon instances.

## Risks
- PIO/DMA transfers require exact alignment, register sequencing, and timeout handling; silent truncation can leave firmware partially loaded.
- Queue sequence ownership is concurrency-sensitive because callbacks, waits, and interrupts share the same ring state.

## Test/Build Signals
- Build coverage should include at least one falcon-backed engine so shared helper symbols are referenced.
- Runtime signals include firmware memory transfer traces, queue command completion, message callbacks, reset/boot polling, and timeout diagnostics.
