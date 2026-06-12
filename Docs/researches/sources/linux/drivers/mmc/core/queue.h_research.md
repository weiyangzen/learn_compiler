# Research: sources/linux/drivers/mmc/core/queue.h

## Purpose
`queue.h` defines the MMC block queue data structures, request wrappers, issue classifications, and helper prototypes shared between `queue.c` and the MMC block implementation.

## Important APIs and Data Structures
- `enum mmc_issued` records request issue outcomes: started, busy, failed to start, or finished.
- `enum mmc_issue_type` classifies requests into sync, direct command, and async issue paths.
- `enum mmc_drv_op` represents driver-private operations carried in block requests: ioctl, RPMB ioctl, boot write protect, get status, and get EXT_CSD.
- `struct mmc_blk_request` groups the MMC request, SBC, main command, stop command, and data payload.
- `struct mmc_queue_req` is the per-request blk-mq PDU with MMC request state, scatterlist, driver op data, retry count, and flags.
- `struct mmc_queue` stores card/context, tag set, request queue, in-flight counters, CQE/recovery state, wait queue, and work items.
- Inline helpers convert between `struct request` and `struct mmc_queue_req`.

## Control Flow
- This header has minimal inline flow: conversions through blk-mq PDU helpers and aggregation of in-flight counts.
- `mmc_tot_in_flight()` sums all issue classes; `mmc_cqe_qcnt()` sums CQE direct-command plus async in-flight requests.

## Dependencies
- Includes Linux block, blk-mq, MMC core, and host headers.
- Forward-declares MMC block private structures consumed by `block.c`.

## Integration Points
- `queue.c` implements the declared lifecycle and queueing functions.
- `block.c` uses these structures to prepare MMC block requests, complete them, and perform recovery.
- Host CQE and HSQ logic depends on `MMC_ISSUE_*` accounting and `MMC_CQE_DCMD_BUSY`.

## Risks
- Changes to `struct mmc_queue_req` alter blk-mq private command size and must stay consistent with request initialization.
- In-flight helper definitions are used for card runtime get/put and CQE retuning decisions; incorrect counts can cause PM or retuning bugs.
- Driver operation enum values are part of internal block-driver dispatch expectations.

## Test and Build Signals
- Build signal is agreement between this header, `queue.c`, and `block.c`.
- Runtime signal is correct handling of normal block I/O, driver private requests, CQE direct commands, and recovery accounting.
