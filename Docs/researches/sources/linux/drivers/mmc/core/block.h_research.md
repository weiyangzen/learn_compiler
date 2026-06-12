# Research: sources/linux/drivers/mmc/core/block.h

## Purpose
Declares the MMC block driver's queue-facing entry points so `queue.c` and related core code can issue, complete, and recover block requests without depending on the full `block.c` implementation details.

## Important APIs/Data Structures
- Forward declarations for `struct mmc_queue`, `struct request`, and `struct work_struct` avoid pulling full definitions into all users.
- `enum mmc_issued` is forward-declared as the issue-result type.
- `mmc_blk_mq_issue_rq()` issues a blk-mq request to the MMC block implementation.
- `mmc_blk_mq_complete()`, `mmc_blk_mq_complete_work()`, and `mmc_blk_mq_recovery()` handle completion and recovery paths.
- `mmc_blk_cqe_recovery()` exposes CQE-specific recovery.

## Control Flow
The header has no runtime flow, but it defines the call boundary: queue code passes requests to `block.c`, completion interrupts/work items call back through these declarations, and recovery code can invoke the appropriate block recovery function.

## Dependencies
Depends only on C forward declarations. Actual definitions live in `block.c`, `queue.c`, and public kernel request/workqueue headers included by callers.

## Integration Points
Included by `block.c` itself and by MMC queue infrastructure. It is part of the private MMC core interface, not a UAPI or host-driver API.

## Risks
Any prototype drift between this header, `block.c`, and `queue.c` will break the `mmc_block` build. Because `enum mmc_issued` is only forward-declared here, callers must include the header that defines the enum before using concrete values.

## Test/Build Signals
Compilation of `mmc_block-objs := block.o queue.o` is the main signal. Successful builds verify the request, queue, workqueue, and issue-result contracts remain consistent.
