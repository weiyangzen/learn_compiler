# Research: sources/linux/drivers/infiniband/core/mad_rmpp.h

## Purpose
`mad_rmpp.h` is the private interface between the MAD core and the kernel RMPP implementation. It exposes only the RMPP result codes and the entry points that `mad.c` needs for send, receive, retry, completion, and cancellation handling.

## Important APIs/Data Structures
- The result enum defines four outcomes: `IB_RMPP_RESULT_PROCESSED`, `IB_RMPP_RESULT_CONSUMED`, `IB_RMPP_RESULT_INTERNAL`, and `IB_RMPP_RESULT_UNHANDLED`.
- `ib_send_rmpp_mad()` starts or classifies outbound RMPP sends.
- `ib_process_rmpp_recv_wc()` consumes, drops, or returns receive WCs after RMPP receive/control processing.
- `ib_process_rmpp_send_wc()` interprets send completions for active RMPP transactions.
- `ib_rmpp_send_handler()` frees internal ACK/NACK/ABORT send buffers and their AHs.
- `ib_cancel_rmpp_recvs()` cancels outstanding RMPP receive transactions for an agent.
- `ib_retry_rmpp()` restarts an RMPP send from the last ACKed segment.

## Control Flow
- `mad.c` checks whether an agent is a kernel RMPP agent and then calls these functions at key state-machine points.
- Send posting calls `ib_send_rmpp_mad()` before falling back to normal `ib_send_mad()`.
- Receive completion calls `ib_process_rmpp_recv_wc()` before invoking the upper receive handler; a `NULL` return means RMPP consumed or dropped the WC.
- Send completion calls `ib_process_rmpp_send_wc()` before completing the send to the user.
- Timeout retry calls `ib_retry_rmpp()` to resend from the last acknowledged segment.
- Agent unregister calls `ib_cancel_rmpp_recvs()` so delayed RMPP work is stopped before agent destruction.

## Dependencies
- This header relies on private types declared in `mad_priv.h`, especially `struct ib_mad_agent_private` and `struct ib_mad_send_wr_private`.
- It also uses public RDMA MAD completion types such as `struct ib_mad_recv_wc` and `struct ib_mad_send_wc`.

## Integration Points
- Included by both `mad.c` and `mad_rmpp.c`; it is not a public RDMA consumer header.
- The result codes are part of the control contract: `CONSUMED` means the normal MAD path should stop, `UNHANDLED` means continue normally, `INTERNAL` means an internal RMPP control send should be completed with the RMPP cleanup handler, and `PROCESSED` means RMPP already adjusted state but normal completion may proceed.

## Risks
- Misinterpreting result codes in `mad.c` changes observable send completion behavior.
- Adding new RMPP states or result codes would require coordinated updates in both the send-posting and send-completion paths.
- The header intentionally hides `struct mad_rmpp_recv`; externalizing that state would enlarge the coupling surface.

## Test/Build Signals
- A core build validates that `mad.c` and `mad_rmpp.c` agree on function signatures and result constants.
- Runtime RMPP tests should confirm each result category: inactive MADs pass through, data sends are consumed while segments are active, internal ACK/NACK sends are cleaned internally, and retries resume from the last ACK.
