# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptpf_mbox.c

## Purpose
Implements the PF side of the OcteonTX CPT VF/PF mailbox protocol. It translates VF control messages into PF queue programming, engine-group binding, type queries, and acknowledgements.

## Important APIs/Data Structures
- `otx_cpt_mbox_intr_handler()` is the exported top-level mailbox interrupt worker.
- `otx_cpt_handle_mbox_intr()` processes one VF mailbox transaction.
- `otx_cpt_cfg_qlen_for_vf()`, `otx_cpt_cfg_vq_priority()`, and `otx_cpt_bind_vq_to_grp()` are the main PF-side control actions.
- `struct otx_cpt_mbox` and mailbox opcode enums from `otx_cpt_common.h` define the protocol payload.

## Control Flow
- The PF interrupt handler reads the mailbox interrupt bitmap and iterates over all VFs with pending bits set.
- For each VF, `otx_cpt_handle_mbox_intr()` reads the two mailbox words, logs the message, and switches on the opcode.
- Control messages either return PF state directly (`READY`, `PF_TYPE`, `VF_UP`) or program PF queue registers (`QLEN`, `VQ_PRIORITY`, `QBIND_GRP`) before sending ACK/NACK-style responses.
- After handling, the PF clears the per-VF mailbox interrupt bit.

## Dependencies
- Uses PF register unions and offsets from `otx_cpt_hw_types.h`.
- Reads engine-group state and microcode capabilities from `otx_cptpf_ucode.h` structures embedded in `struct otx_cpt_device`.

## Integration Points
- Acts as the runtime control plane between VF bring-up code in `otx_cptvf_mbox.c` / `otx_cptvf_main.c` and PF management state.
- Connects VF group binding requests to the PF engine-group configuration created by the microcode manager.

## Risks
- VF queue programming is done directly from mailbox messages, so malformed or unexpected sequencing could leave queue state partially configured.
- `otx_cpt_bind_vq_to_grp()` infers returned VF type from microcode contents; stale or mirrored group state would mislead VFs.
- The PF iterates across `max_vfs` on each mailbox interrupt, so scaling assumptions are tied to the hardware limit.

## Test/Build Signals
- Runtime signals include successful VF ready handshakes, queue length programming, engine-group binding, and correct ACK/NACK behavior.
- Negative-path tests should cover invalid group IDs, disabled groups, and VF requests beyond `max_vfs`.
