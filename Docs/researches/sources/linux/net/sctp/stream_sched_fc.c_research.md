# Research: sources/linux/net/sctp/stream_sched_fc.c

## Purpose
`stream_sched_fc.c` implements Fair Capacity and Weighted Fair Queueing SCTP stream schedulers for RFC 8260-style outbound scheduling. Both schedulers share the same list and dequeue mechanics; WFQ additionally exposes per-stream weights.

## Important APIs/Data Structures
The file registers `sctp_sched_fc` under `SCTP_SS_FC` and `sctp_sched_wfq` under `SCTP_SS_WFQ`. Per-stream state lives in `struct sctp_stream_out_ext`: `fc_list`, `fc_length`, and `fc_weight`. `stream->fc_list` orders active streams by normalized transmitted length.

## Control Flow
Initialization creates the global fair-capacity list and per-stream list nodes with weight 1 and length 0. Enqueue schedules the stream for the first chunk of a datamsg if it is not already active. Dequeue picks `stream->out_curr` when message-continuation rules require it, otherwise the first active stream from `fc_list`, then removes the chunk from common outqueue/list state. Dequeue completion adds the transmitted skb length to that stream's `fc_length`, periodically normalizes all lengths near `U32_MAX`, removes the stream if empty, or repositions it so lower normalized usage is preferred.

## Dependencies
It depends on the common scheduler helpers in `stream_sched.c`, SCTP chunk/datamsg list layout, `SCTP_SO(stream, sid)->ext`, and Linux list primitives.

## Integration Points
Registered ops are selected through `sctp_sched_set_sched`. WFQ values are set and read through `sctp_sched_set_value`/`get_value`; FC ignores values. The outqueue invokes enqueue/dequeue/dequeue_done while transmitting user data.

## Risks
Weighted comparisons use cross multiplication with `u64`; preserving this avoids division and overflow in typical ranges. Length normalization iterates all outbound streams and must tolerate missing extensions. Incorrect list repositioning can starve streams or leave active streams unreachable.

## Test/Build Signals
Build requires `SCTP_SS_FC` and `SCTP_SS_WFQ` enum values. Tests should verify WFQ rejects zero weight, weighted scheduling proportions, fair-capacity rotation with variable skb lengths, scheduler switching with queued data, and overflow normalization behavior.
