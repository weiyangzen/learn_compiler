# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/falcon/msgq.c

## Purpose
- Implements Falcon message queue handling, including ring reads, callback dispatch, init-message waits, and queue lifetime.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_falcon_msgq_open`, `nvkm_falcon_msgq_close`, `nvkm_falcon_msgq_empty`, `nvkm_falcon_msgq_pop`, `nvkm_falcon_msgq_read`, `nvkm_falcon_msgq_exec`, `nvkm_falcon_msgq_recv`, `nvkm_falcon_msgq_recv_initmsg`, `nvkm_falcon_msgq_init`, `nvkm_falcon_msgq_del`, plus 1 more.

## Control Flow
- Message receive opens the queue, reads a header and payload, dispatches matching callbacks, commits the queue head, and repeats until empty.
- Init-message waiting loops around the same receive path until the expected firmware message is observed or a timeout expires.

## Dependencies
- Includes `qmgr.h`.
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
