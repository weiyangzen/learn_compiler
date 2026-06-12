# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptvf_mbox.c

## Purpose
This file implements the VF side of PF/VF mailbox transport. It adds a bounce-buffer model for composing mailbox traffic safely, handles PF->VF mailbox interrupts and responses, and provides small request helpers for querying engine-group numbers, LF limits, and engine capabilities from the PF.

## Important APIs/data structures
- Bounce-buffer support:
  - `otx2_cpt_mbox_bbuf_init()`
  - `otx2_cpt_sync_mbox_bbuf()`
- IRQ/worker:
  - `otx2_cptvf_pfvf_mbox_intr()`
  - `otx2_cptvf_pfvf_mbox_handler()`
- Response decoder:
  - `process_pfvf_mbox_mbox_msg()`
- Request helpers:
  - `otx2_cptvf_send_eng_grp_num_msg()`
  - `otx2_cptvf_send_kvf_limits_msg()`
  - `otx2_cptvf_send_caps_msg()`

## Control flow
- During mailbox init, `otx2_cpt_mbox_bbuf_init()` allocates a software buffer and repoints `mdev->mbase` to it so the VF composes messages outside live hardware mailbox memory.
- On interrupt, `otx2_cptvf_pfvf_mbox_intr()` schedules ordered work and acknowledges the VF interrupt bit.
- The worker first synchronizes the hardware mailbox region into the bounce buffer, then parses each response and updates VF-owned state:
  - `vf_id` from `MBOX_MSG_READY`,
  - LF attach flags,
  - MSI-X offsets,
  - AF register readback values,
  - negotiated engine-group numbers,
  - kernel-VF LF limits,
  - engine capability words.
- The send helpers all allocate one request/response slot, populate headers and payloads, then delegate send/wait behavior to `otx2_cpt_send_mbox_msg()`.

## Dependencies
- Uses `otx2_cpt_common.h`, `otx2_cptvf.h`, and `rvu_reg.h`.
- Depends on mailbox helper routines from `otx2_cpt_mbox_common.c`.
- Consumes response message formats defined in common mailbox headers.

## Integration points
- `otx2_cptvf_main.c` calls the send helpers during LF initialization and probe.
- Common LF mailbox helpers depend on this file to reflect attach state, LF MSI-X offsets, and AF register read values into `struct otx2_cptlfs_info`.
- Capability words cached here drive SG-format selection in VF probe.

## Risks
- The bounce-buffer scheme assumes correct sync boundaries from hardware mailbox memory; wrong size accounting would parse stale or truncated messages.
- `process_pfvf_mbox_mbox_msg()` silently ignores some response types and only logs unsupported IDs, so protocol drift can be easy to miss until later stages fail.
- VF `pcifunc` formation in request helpers depends on negotiated `vf_id`; sending before `READY` completes would be invalid.

## Test/build signals
- Runtime signal: VF probe requires `READY`, `GET_CAPS`, `GET_ENG_GRP_NUM`, and `GET_KVF_LIMITS` to succeed through this path.
- Successful LF attach and interrupt registration also rely on correct `MSIX_OFFSET` handling here.
