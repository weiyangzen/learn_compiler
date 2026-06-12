# Research: sources/linux/drivers/scsi/elx/libefc/efc_els.c

## Purpose
Builds, sends, completes, retries, and frees FC ELS, CT, and BLS discovery IOs. It provides the protocol message constructors used by the fabric and device state machines.

## Important APIs/Data Structures
- Allocation/lifetime: `efc_els_io_alloc`, `efc_els_io_alloc_size`, `efc_els_io_free`, `_efc_els_io_free`, and `efc_els_io_cleanup`.
- Request senders: `efc_send_plogi`, `efc_send_flogi`, `efc_send_fdisc`, `efc_send_prli`, `efc_send_logo`, `efc_send_adisc`, `efc_send_scr`.
- Response senders: `efc_send_ls_rjt`, `efc_send_plogi_acc`, `efc_send_flogi_p2p_acc`, `efc_send_prli_acc`, `efc_send_prlo_acc`, `efc_send_ls_acc`, `efc_send_logo_acc`, `efc_send_adisc_acc`.
- Name-server CT senders: `efc_ns_send_rftid`, `efc_ns_send_rffid`, `efc_ns_send_gidpt`.
- Other IO: `efc_send_ct_rsp`, `efc_send_bls_acc`, `efc_disc_io_complete`.

## Control Flow
An ELS/CT sender allocates an `efc_els_io_req` from the pool, allocates coherent request/response DMA, builds the FC payload, fills `struct efc_disc_io`, increments the node's request or completion counter, and calls `tt.send_els`. Hardware completion calls `efc_disc_io_complete`, which invokes the stored callback. Request completions post `EFC_EVT_SRRS_ELS_REQ_OK`, fail, reject, or retry after logical busy/timeout. Response completions post `EFC_EVT_SRRS_ELS_CMPL_OK` or fail. Cleanup posts the node event and drops the IO reference.

## Dependencies
Depends on `efclib.h` structures, FC protocol structures from kernel FC headers, SLI-4 WCQE status codes, DMA APIs, mempools, timers, and backend callbacks `tt.send_els` and `tt.send_bls`.

## Integration Points
Device and fabric state machines call these send helpers, then wait for posted events from the completion callbacks. `efc_node.c` uses `efc_send_ct_rsp` for unsupported CT requests and `efc_send_bls_acc` for ABTS handling. The ELS IO list and counters integrate with node shutdown quiescence in `efc_node.c`.

## Risks
Request/response counter balance is critical; a missed decrement can stall shutdown, while an extra decrement trips `WARN_ON`. Retry paths decrement `els_req_cnt` before delayed retry and rely on reusing the same IO. DMA allocation failure paths must free partially allocated resources. The source snapshot contains an apparent extra brace after `efc_els_send_rsp`, which is a build-risk signal.

## Test/Build Signals
Build should catch payload structure/prototype mismatches. Runtime validation should cover successful and failed PLOGI/FLOGI/FDISC/PRLI/LOGO/ADISC/SCR, LS_RJT busy retry, local reject timeout retry, CT GID_PT response sizing, BLS ACC, allocation failure, and shutdown with in-flight ELS IOs.
