# Research: sources/linux/drivers/crypto/cavium/cpt/cptpf_mbox.c

## Purpose
- Handles PF-side mailbox communication with VFs, translating VF configuration requests into PF register programming and acknowledgements.

## Important APIs/Data Structures
- `cpt_send_msg_to_vf()` and `cpt_mbox_send_ack()` write reply messages into PF-owned VF mailbox registers.
- `cpt_cfg_qlen_for_vf()`, `cpt_cfg_vq_priority()`, and `cpt_bind_vq_to_grp()` convert mailbox payloads into queue-control CSR updates.
- `cpt_handle_mbox_intr()` processes one VF’s message, and `cpt_mbox_intr_handler()` scans the PF mailbox interrupt bitmap.

## Control Flow
- On mailbox interrupt, `cpt_mbox_intr_handler()` reads `CPTX_PF_MBOX_INTX(0, 0)`, iterates all possible VFs, and for each asserted bit calls `cpt_handle_mbox_intr()` then clears the interrupt.
- `cpt_handle_mbox_intr()` reads `MBOX[0]` and `MBOX[1]`, switches on opcode, updates VF state, configures PF queue registers, or replies with VF type/group information.
- `CPT_MSG_READY` is special: the PF echoes back the VF number rather than a plain ACK.

## Dependencies
- Depends on PF state from `struct cpt_device`, VF bookkeeping in `vfinfo[]`, and register unions in `cpt_hw_types.h`.
- Uses module refcount helpers `try_module_get()` and `module_put()` for VF up/down tracking.

## Integration Points
- Called from the PF MSI-X interrupt handler in `cptpf_main.c`.
- Interoperates directly with the VF mailbox client in `cptvf_mbox.c`.
- Queue length, queue priority, and group-binding operations feed into the VF’s later command submission path.

## Risks
- The protocol is narrow and synchronous; unsupported mailbox messages are only logged, not negatively acknowledged.
- `cpt_bind_vq_to_grp()` interprets mailbox data as a group index into already-loaded microcode slots, so missing firmware groups break VF setup.
- PF queue `cont_err` is forced on when setting queue length, which changes queue fault behavior globally for that VF.

## Test/Build Signals
- Build signal: PF module links this file as part of `cptpf.o`.
- Runtime signal: VF probe should only succeed if READY/QLEN/QBIND/VQ_PRIORITY/UP exchanges complete through this code without timeout.
