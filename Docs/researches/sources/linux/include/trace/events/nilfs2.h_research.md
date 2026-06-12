# Research: sources/linux/include/trace/events/nilfs2.h

## Purpose
Defines the `nilfs2` trace system for NILFS2 segment construction, transaction, segment-usage, and metadata block paths.

## Important APIs/Data Structures
`nilfs2_collection_stage_transition`, `nilfs2_transaction_transition`, `nilfs2_segment_usage_check`, `nilfs2_segment_usage_allocated`, `nilfs2_segment_usage_freed`, `nilfs2_mdt_insert_new_block`, and `nilfs2_mdt_submit_block`. The header also maps collection stage names outside multi-read inclusion.

## Control Flow
NILFS2 call sites emit state transitions and segment/metadata operations. Assignments snapshot stage names, transaction states, segment numbers, block numbers, inode numbers, modes, buffer state, and return/status values.

## Dependencies
Includes `linux/tracepoint.h`; depends on NILFS2 caller-provided values and symbolic stage strings declared in the header.

## Integration Points
Filesystem code can trace cleaner/segment-constructor progress, transaction lifecycle, segment usage allocation/freeing, and metadata block insertion/submission under the `nilfs2` namespace.

## Risks
Trace accuracy depends on callers using consistent stage/state values. Segment and inode identifiers expose filesystem layout. The stage string table must remain aligned with NILFS2 state-machine changes.

## Test/Build Signals
A build catches trace format/type mismatches. Runtime signals are ordered collection and transaction transitions during NILFS2 mount, writeback, and cleaner activity.
