# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptpf_mbox.c

## Purpose
This file implements PF mailbox policy in both directions: VF<->PF request handling and AF<->PF response/request handling. It answers PF-owned VF queries locally when possible, forwards unsupported VF requests to AF, configures inline RX-IPsec LFs, mirrors AF responses back to the correct VF, and services AF “up” messages such as CPT instruction injection via LMTST.

## Important APIs/data structures
- VF request handling: `cptpf_handle_vf_req()`, `handle_msg_get_caps()`, `handle_msg_get_eng_grp_num()`, `handle_msg_kvf_limits()`, `handle_msg_rx_inline_ipsec_lf_cfg()`, and `forward_to_af()`.
- Inline RX-IPsec helpers: `send_inline_ipsec_inbound_msg()`, `rx_inline_ipsec_lf_cfg()`, `otx2_inline_cptlf_setup()`, `otx2_inline_cptlf_cleanup()`.
- PF IRQ/workers: `otx2_cptpf_vfpf_mbox_intr()`, `otx2_cptpf_vfpf_mbox_handler()`, `otx2_cptpf_afpf_mbox_intr()`, `otx2_cptpf_afpf_mbox_handler()`, `otx2_cptpf_afpf_mbox_up_handler()`.
- AF response processing: `process_afpf_mbox_msg()`, `forward_to_vf()`.
- AF up-message processing: `handle_msg_cpt_inst_lmtst()` and `process_afpf_mbox_up_msg()`.

## Control flow
- VF mailbox IRQs identify which VF signaled and queue that VF’s ordered work item.
- The VF mailbox worker parses all VF requests from the mailbox bounce area, stamps in the correct `pcifunc`, then either:
  - answers locally for engine-group numbers, caps, kernel-VF limits, and RX-inline-IPsec configuration, or
  - forwards the opaque request payload to AF and later mirrors AF’s response back.
- Inline RX-IPsec configuration allocates PF-owned LFs on CPT0 and optionally CPT1, restricts them to the IE engine group, registers misc IRQs, then pushes NIX/CPT inline-IPsec config messages to AF.
- AF mailbox IRQs multiplex normal responses and AF “up” messages; each gets its own worker.
- The normal AF worker either updates PF-owned state (`pf_id`, LF attach flags, MSI-X offsets, AF register readbacks) or forwards responses to the appropriate VF mailbox.
- The AF-up worker currently supports `MBOX_MSG_CPT_INST_LMTST`, which injects one CPT instruction through the inline LF and sends a simple response upstream.

## Dependencies
- Uses common mailbox helpers from `otx2_cpt_mbox_common.c`.
- Depends on `otx2_cptpf.h` for PF/VF/LF state, `rvu_reg.h` for IRQ registers, and `otx2_cptlf.c` for LF init/IRQ registration.
- Relies on engine-group lookup from `otx2_cptpf_ucode.c`.

## Integration points
- VF bring-up depends on this file for `MBOX_MSG_GET_CAPS`, `MBOX_MSG_GET_ENG_GRP_NUM`, and `MBOX_MSG_GET_KVF_LIMITS`.
- PF inline-IPsec provisioning depends on `otx2_inline_cptlf_setup()` and AF config messages emitted here.
- Common mailbox helpers depend on this file’s AF response processing to set `lfs->are_lfs_attached`, LF MSI-X offsets, and register readback values.

## Risks
- `forward_to_af()` preserves most VF request headers/payloads but normalizes `-EIO` handling specially; transport failure to AF can starve all VF requests.
- Inline-IPsec setup manages two LF bundles on dual-block devices and uses `rsrc_req_blkaddr` to steer response interpretation; mismatches would corrupt the wrong LF state.
- VF request validation is minimal beyond signature/id handling, so malformed but syntactically valid requests mostly rely on AF or downstream helpers to reject them.

## Test/build signals
- Runtime signal: VF mailbox requests for caps/group/limits must succeed for VF probe to continue.
- Inline-IPsec configuration success requires LF attach, MSI-X offset assignment, misc IRQ registration, and AF acceptance of NIX/CPT config messages.
- AF-up message support can be validated by observing successful `MBOX_MSG_CPT_INST_LMTST` responses.
