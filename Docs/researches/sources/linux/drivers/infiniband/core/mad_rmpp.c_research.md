# Research: sources/linux/drivers/infiniband/core/mad_rmpp.c

## Purpose
`mad_rmpp.c` implements kernel-side Reliable Multi-Packet Protocol (RMPP) support for MAD agents. It segments outbound RMPP data MADs, processes ACK/STOP/ABORT control messages, reassembles inbound multi-segment receives, manages receive windows, handles timeouts, and turns internal RMPP sends into normal MAD send completions.

## Important APIs/Data Structures
- Exported internal entry points are `ib_send_rmpp_mad()`, `ib_process_rmpp_recv_wc()`, `ib_process_rmpp_send_wc()`, `ib_retry_rmpp()`, `ib_rmpp_send_handler()`, and `ib_cancel_rmpp_recvs()`.
- `struct mad_rmpp_recv` tracks one inbound RMPP transaction: owning agent, timeout/cleanup delayed works, AH for ACK/NACK responses, current receive WC, current segment, window values, transaction ID, source QP/LID, class metadata, base version, state, locks, and refcount.
- `enum rmpp_state` distinguishes active receive, timeout, and complete states.
- Send-side state is stored in `struct ib_mad_send_wr_private`: `seg_num`, `newwin`, `last_ack`, `last_ack_seg`, `cur_seg`, `pad`, and the `rmpp_list` segment list built by `mad.c`.

## Control Flow
- Receive processing starts in `ib_process_rmpp_recv_wc()`. Non-active RMPP packets pass through unchanged; bad RMPP versions trigger abort/NACK; DATA, ACK, STOP, and ABORT types dispatch to specialized handlers.
- DATA segment 1 enters `start_rmpp()`, which creates a `mad_rmpp_recv`, installs it on `agent->rmpp_list`, schedules a receive timeout if more segments are expected, expands `newwin`, and ACKs the first window.
- Later DATA segments enter `continue_rmpp()`, which finds the transaction, rejects timed-out/out-of-window segments, drops duplicates after re-ACKing, inserts the segment in ordered position, advances contiguous `seg_num`, expands the window at window boundaries, and completes when the last flag is contiguous.
- `complete_rmpp()` ACKs the completed message, computes final MAD length from segment count and padding, schedules delayed cleanup, and returns the assembled receive WC to `mad.c`.
- ACK processing in `process_rmpp_ack()` validates status and window values, finds the matching send WR, advances `last_ack`, resets retries on progress, sends additional segments when the window allows, and completes no-response sends after the final ACK.
- `ib_send_rmpp_mad()` starts outbound DATA segmentation with `send_next_seg()` and consumes normal MAD completion until RMPP is ready for upper-layer completion.
- `ib_process_rmpp_send_wc()` decides whether a send completion belongs to RMPP internal flow, whether to wait for ACK, send another segment, or let `mad.c` complete the original send.
- `ib_retry_rmpp()` resets the send pointer to the last ACKed segment and retransmits from there.

## Dependencies
- Depends on private MAD structures and functions from `mad_priv.h`, especially `ib_send_mad()`, `ib_find_send_mad()`, `ib_mad_complete_send_wr()`, `ib_mark_mad_done()`, and `ib_reset_mad_timeout()`.
- Uses public MAD/RMPP definitions from RDMA headers through `mad_priv.h`, including `struct ib_rmpp_mad`, RMPP flags, segment numbers, payload/window fields, and RMPP status codes.
- Uses address handles created from receive WCs (`ib_create_ah_from_wc()`), destroyed by `rdma_destroy_ah()`, and posts ACK/NACK/ABORT messages through the normal MAD send path.

## Integration Points
- `mad.c` calls this file from receive completion, send posting, send completion, timeout retry, and agent cancellation paths.
- Internal ACK/NACK sends use `ib_create_send_mad()` and `ib_post_send_mad()` with `ib_rmpp_send_handler()` as the cleanup path.
- RMPP receive completion returns a normal `struct ib_mad_recv_wc` whose `rmpp_list` contains all segment buffers for upper-layer consumption and later freeing through `ib_free_recv_mad()`.

## Risks
- Window and segment accounting must be exact; accepting out-of-window or duplicate first segments can corrupt an assembled MAD or drive protocol aborts.
- Ownership is split between the original receive WC, additional segment WCs, delayed cleanup, and upper-layer receive handlers. Incorrect state transitions can leak or double-free segment buffers.
- Timeouts are hard-coded fallbacks where packet lifetime is not available: receive timeout is 40 seconds, cleanup is 10 seconds, and ACK wait can be capped at 2 seconds.
- ACK/ABORT paths call back into the general MAD send engine while holding or dropping locks carefully; lock ordering changes could deadlock with `mad.c`.
- OPA RMPP data sizing differs from IB RMPP data sizing in `get_mad_len()`.

## Test/Build Signals
- Compile with `mad.c` because all APIs are internal to the MAD core.
- Runtime tests should include single-segment RMPP, multi-segment in-order receive, duplicate segment receive, out-of-window receive, STOP/ABORT handling, ACK retry, final-ACK no-response completion, and agent unregister while RMPP receives are pending.
- Useful failure signals include unexpected RMPP abort statuses, response timeouts after ACK progress, leaked AHs, or receive WCs not freed after cancellation.
