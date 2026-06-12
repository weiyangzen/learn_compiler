# Research: sources/linux/drivers/gpu/drm/xe/xe_tlb_inval_job.h

## Purpose
Declares the TLB invalidation job API used by VM and migration scheduling paths.

## Important APIs/Data Structures
The header forward-declares `xe_tlb_inval_job` and exposes create, page-reclaim attach, dependency preallocation, push, get, and put functions.

## Control Flow
Callers create a job, optionally embed page reclaim data and preallocate dependency storage, push it with a dependency fence, then drop references with `put()`.

## Dependencies
Uses Linux types and forward declarations for dma fences, dependency scheduler, exec queue, migrate, page reclaim list, TLB invalidation client, and VM.

## Integration Points
Included by VM unbind, page reclaim, and migration code that needs ordered TLB invalidation work.

## Risks
The header documents a lifetime API but cannot enforce the required create/push/put pairing or preallocation before unsignaled dependency push.

## Test/Build Signals
Compile scheduling users and test reference balancing through normal completion and error paths.
