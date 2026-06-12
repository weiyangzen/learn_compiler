# Research: sources/linux/drivers/infiniband/sw/rdmavt/pd.c

## Purpose
This file implements rdmavt protection-domain allocation and deallocation. It tracks PD counts against device limits and records whether a PD belongs to a user context.

## Important APIs/Data Structures
The public functions are `rvt_alloc_pd()` and `rvt_dealloc_pd()`. It uses `struct rvt_dev_info` counters/locks, device property `max_pd`, and `struct rvt_pd` with its `user` flag.

## Control Flow
Allocation obtains the device from `ibpd`, locks `n_pds_lock`, rejects allocation when `n_pds_allocated` reaches `max_pd`, increments the count, unlocks, and sets `pd->user` based on whether `udata` is present. Deallocation locks, decrements the count, unlocks, and returns success.

## Dependencies
It depends on RDMA core PD allocation having already initialized `ibpd`, rdmavt type conversion helpers, and device parameters in `rvt_dev_info`.

## Integration Points
PDs created here are used by rdmavt MR, QP, AH, and access-check logic. The `user` flag affects DMA MR and zero-LKEY access rules in MR code.

## Risks
The count is simple and assumes every successful allocation is paired with one deallocation. Underflow is not guarded in dealloc. Device `max_pd` must be initialized before the callback is used.

## Test/Build Signals
Signals include successful kernel and user PD allocation, rejection at `max_pd`, correct `user` flag propagation, and count returning to zero after teardown.
