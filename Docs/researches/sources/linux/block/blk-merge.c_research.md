# Research: sources/linux/block/blk-merge.c

## Purpose
This file contains the block layer’s bio splitting and request/bio merge logic. It is responsible for turning arbitrary bios into queue-limit-compliant pieces and for coalescing adjacent operations when doing so preserves correctness and driver constraints.

## Important APIs/Data Structures
Key exported APIs include `bio_submit_split_bioset()`, `bio_split_io_at()`, `bio_split_to_limits()`, `blk_bio_list_merge()`, `blk_mq_sched_try_merge()`, and `blk_attempt_req_merge()`. Important internal helpers cover geometry and segment accounting (`bvec_split_segs()`, `blk_recalc_rq_segments()`), compatibility checks (`blk_rq_merge_ok()`), and actual merge execution (`bio_attempt_back_merge()`, `bio_attempt_front_merge()`, `attempt_merge()`). The file primarily mutates `struct bio`, `struct request`, queue limits, integrity segment counts, and crypto context state.

## Control Flow
On the split side, helpers inspect each bio vector against DMA alignment, segment limits, virtual-boundary gaps, max sectors, discard granularity, zone-append constraints, and atomic-write boundaries. If a bio exceeds a limit, `bio_split_io_at()` returns the sector boundary for a safe split or an error if no valid split exists. On the merge side, callers first screen compatibility through `blk_rq_merge_ok()`, then classify the adjacency as back, front, or discard merge with `blk_try_merge()`, and finally execute low-level checks such as gap detection, integrity compatibility, cgroup/crypto compatibility, max-sector limits, and scheduler vetoes before linking the bio or request into the existing chain.

## Dependencies
The file depends on queue-limit definitions from the core block layer, integrity merge helpers, blkcg mergeability checks, request-crypto compatibility helpers, zoned-write plugging state, scheduler hooks from `blk-mq-sched.h`, and request-qos merge notification. It also emits block tracepoints for split and merge activity.

## Integration Points
This is a central integration node for block submission: mapping code asks it whether a bio can be appended without splitting, submit paths call the split helpers before dispatch, plug merging uses it to coalesce in-task request lists, and elevator-aware mq schedulers use `blk_mq_sched_try_merge()` to merge against scheduler-managed requests. It also updates I/O statistics and invokes `elv_merged_request()` / `elv_merge_requests()` so schedulers can react to changed request shapes.

## Risks
The logic is highly stateful because a successful merge must update segment counts, failfast flags, sector accounting, gap bits, crypto state, and sometimes scheduler bookkeeping in a consistent order. Small mistakes can silently generate invalid SG layouts or merge requests that violate zone-write, atomic-write, or integrity constraints. The file also contains explicit behavior for `REQ_NOWAIT` and polled I/O when splitting is required, so error handling must remain aligned with submit-side expectations.

## Test/Build Signals
Build signals are successful export of the split and merge helpers and clean linkage against integrity, throttle, rq_qos, and scheduler symbols. Runtime signals include block tracepoints for `block_split` and merge events, correct bio splitting at device limits, preserved request statistics, and absence of invalid SG or zone-append requests reaching drivers.
