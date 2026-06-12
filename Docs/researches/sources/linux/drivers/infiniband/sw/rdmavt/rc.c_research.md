# Research: sources/linux/drivers/infiniband/sw/rdmavt/rc.c

## Purpose
`rc.c` provides small but central Reliable Connected transport helpers for RDMAVT: AETH credit generation, credit consumption on ACK reception, and SGE rewind for retries/read restarts.

## Important APIs/Data Structures
The exported functions are `rvt_compute_aeth`, `rvt_get_credit`, and `rvt_restart_sge`. The file defines `credit_table`, mapping AETH credit encodings to receive credits. It operates on `struct rvt_qp`, `struct rvt_rq`, `struct rvt_sge_state`, and `struct rvt_swqe`.

## Control Flow
`rvt_compute_aeth` builds an AETH value from `qp->r_msn`. For SRQ-backed QPs it marks credits invalid because SRQs do not expose per-QP receive credits. For non-SRQ QPs it reads cached RQ count or computes count from head/tail, clamps suspicious user-visible indices, then binary-searches `credit_table` to select an AETH credit code. `rvt_get_credit` decodes an ACK's credit field while the send lock is held, enables unlimited credit when the field is invalid, or advances `s_lsn` and reschedules send when credit unblocks a waiting QP. `rvt_restart_sge` resets an SGE state from a send WQE and skips to the requested byte offset.

## Dependencies
The file depends on `rdmavt_qp.h`, `ib_hdrs.h`, RDMA AETH/MSN macros, RQ count helpers, memory-barrier-safe queue access macros, and driver scheduling callback `driver_f.schedule_send`.

## Integration Points
RC requester/responder code uses these helpers when forming ACKs, processing ACK credit, and retrying operations. `qp.c` supplies receive queue state, and lower drivers use these exported symbols from packet-processing code outside this file.

## Risks
Credit computation deliberately tolerates non-atomic user head/tail reads, so correctness depends on later ACKs repairing transient fuzziness. Bad handling of invalid credit could deadlock senders or overrun receivers. SGE rewind must remain consistent with WQE layout and `rvt_skip_sge`.

## Test/Build Signals
Compile signals are exported-symbol linkage from lower RDMAVT drivers. Runtime signals include RC flow-control tests, SRQ-backed RC tests where credits must be invalid, retry/read restart tests, and workloads that block on `RVT_S_WAIT_SSN_CREDIT` and resume after ACK credit.
