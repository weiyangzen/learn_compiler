# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptvf_mbox.c

## Purpose
Implements the VF side of the OcteonTX CPT PF/VF mailbox protocol. It sends synchronous control messages to the PF during bring-up and teardown and interprets PF responses that identify the VF, confirm configuration, or reject requests.

## Important APIs/Data Structures
- `otx_cptvf_handle_mbox_intr()` is the inbound PF message handler.
- `cptvf_send_msg_to_pf_timeout()` is the synchronous request helper with a 2-second polling timeout.
- Exported request helpers are `otx_cptvf_check_pf_ready()`, `otx_cptvf_send_vq_size_msg()`, `otx_cptvf_send_vf_to_grp_msg()`, `otx_cptvf_send_vf_priority_msg()`, `otx_cptvf_send_vf_up()`, and `otx_cptvf_send_vf_down()`.
- Uses `struct otx_cpt_mbox` and shared mailbox opcodes from `otx_cpt_common.h`.

## Control Flow
- VF code prepares a mailbox payload and calls `cptvf_send_msg_to_pf_timeout()`, which clears ack state, writes the MMIO mailbox registers, and polls `pf_acked` / `pf_nacked`.
- PF responses arrive through the VF misc interrupt path, which invokes `otx_cptvf_handle_mbox_intr()`.
- The inbound handler updates VF state based on opcode: assigns `vfid`, records `num_vfs`, captures returned `vftype`, or marks ACK/NACK completion.

## Dependencies
- Depends on VF shared state in `struct otx_cptvf`.
- Uses MMIO mailbox offsets from `otx_cpt_hw_types.h`.
- Requires the misc interrupt path in `otx_cptvf_main.c` to be working for synchronous waits to complete.

## Integration Points
- This file is the VF control-plane peer to `otx_cptpf_mbox.c`.
- It is on the critical path for VF probe, group changes from sysfs, and clean VF shutdown.

## Risks
- The timeout-based polling model is simple but blocks probe or sysfs writes on PF responsiveness.
- Ack state is shared through booleans in `struct otx_cptvf`; unexpected or out-of-order PF messages would be hard to distinguish.
- Error reporting is coarse: NACK becomes `-EINVAL`, timeout becomes `-EBUSY`, which may hide richer PF-side causes.

## Test/Build Signals
- Runtime signals include successful PF readiness negotiation, group and priority changes via sysfs, and a clean `VF_DOWN` exchange on remove.
- Failure tests should cover PF non-responsiveness, explicit NACKs, and unexpected opcode responses.
