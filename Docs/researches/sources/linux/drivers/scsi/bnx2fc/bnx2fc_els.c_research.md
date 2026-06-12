# Research: sources/linux/drivers/scsi/bnx2fc/bnx2fc_els.c

## Purpose
`bnx2fc_els.c` implements Extended Link Service support for the FCoE offload driver. It handles offloaded ELS request submission, ELS completions, recovery ELS flows such as RRQ/REC/SRR, ADISC/LOGO/RLS forwarding back into libfc, and fabric-login/logout response hooks that update the FCoE source MAC.

## Important APIs/Data Structures
Important exported/internal functions:

- `bnx2fc_send_rrq()`, `bnx2fc_send_rec()`, and `bnx2fc_send_srr()`: recovery ELS send paths for aborted or sequence-error I/O.
- `bnx2fc_send_adisc()`, `bnx2fc_send_logo()`, `bnx2fc_send_rls()`: submit libfc-provided ELS payloads through the offloaded target.
- `bnx2fc_initiate_els()`: common allocator/initializer/posting path for ELS middle-path commands.
- `bnx2fc_process_els_compl()`: completion path that copies firmware-provided FC headers and invokes request callbacks.
- `bnx2fc_elsct_send()`: libfc ELS/CT send hook that intercepts FLOGI/FDISC and fabric LOGO responses.
- `bnx2fc_flogi_resp()` and `bnx2fc_logo_resp()`: response wrappers that update FCoE MAC state before delegating to libfc.

Key structures are `struct bnx2fc_cmd`, `struct bnx2fc_mp_req`, `struct bnx2fc_els_cb_arg`, `struct bnx2fc_rport`, libfc `struct fc_frame`, and FC ELS payload structures such as `fc_els_rrq`, `fc_els_rec`, `fc_els_srr`, `fc_els_adisc`, `fc_els_logo`, and `fc_els_rls`.

## Control Flow
Normal offloaded ELS flow starts with a public send helper allocating a callback argument and calling `bnx2fc_initiate_els()`. The common path verifies remote-port, lport, link, and session readiness, allocates an ELS/TM command, initializes middle-path DMA buffers, fills the ELS payload and FC header, initializes the task context, optionally arms a command timer, adds the XID to the SQ, queues the command on `els_queue`, and rings the doorbell.

Completion arrives through `bnx2fc_process_els_compl()`, which handles timer races, removes the command from the active queue, copies the response FC header and payload length from the task context, calls the stored callback, and drops the command reference. ADISC/LOGO/RLS callbacks rebuild an FC frame and deliver it to `bnx2fc_process_l2_frame_compl()` for libfc exchange completion. RRQ/REC/SRR callbacks perform recovery-specific retry, cleanup, ABTS, sequence cleanup, or I/O repost decisions based on response opcode and original I/O state.

FLOGI/FDISC response interception in `bnx2fc_elsct_send()` lets the driver derive the source FCoE MAC from granted MAC, selected FCF map, or default FCoE MAC generation before calling the standard libfc response handler. Fabric LOGO clears the MAC on successful response.

## Dependencies
This file depends on `bnx2fc.h` for all private structures and prototypes, and on libfc/libfcoe helpers included there: `fc_elsct_send()`, `fc_lport_flogi_resp()`, `fc_lport_logo_resp()`, `fc_frame_*()`, `__fc_fill_fc_hdr()`, `fc_remote_port_chkready()`, `fc_fcoe_set_mac()`, and FC ELS constants. It also calls cross-file driver functions from `bnx2fc_hwi.c`, `bnx2fc_io.c`, and target code, including task initialization, SQ posting, cleanup, ABTS, sequence cleanup, and L2 completion handling.

## Integration Points
The file integrates upward with libfc through `bnx2fc_elsct_send()` and L2-frame completion reconstruction. It integrates downward with firmware through `bnx2fc_init_mp_task()`, `bnx2fc_add_2_sq()`, and `bnx2fc_ring_doorbell()`. It integrates laterally with I/O recovery by driving REC/SRR/RRQ, cleanup, ABTS, and command repost logic for failed or uncertain exchanges.

## Risks
ELS paths are highly asynchronous and race with timers, session teardown, and I/O completion. The code uses request flags, krefs, and target locks to coordinate, but callbacks must avoid double-freeing callback arguments or command references. Recovery flows have several paths that unlock/relock `tgt_lock` around new ELS sends. Response reconstruction uses fixed buffers and validates against `PAGE_SIZE`, but malformed firmware lengths or unexpected ELS opcodes can still lead to dropped recovery. Correct FC header endian conversion is essential because headers are copied through task-context words.

## Test/Build Signals
Build signals are successful compilation with libfc/libfcoe and `bnx2fc_hwi.c` symbols. Runtime signals include successful FLOGI/FDISC MAC updates, ADISC/LOGO/RLS completion delivery to libfc, RRQ after abort, REC/SRR recovery on sequence errors, no timer/completion double-completion warnings, and clean target teardown while ELS work is outstanding.
