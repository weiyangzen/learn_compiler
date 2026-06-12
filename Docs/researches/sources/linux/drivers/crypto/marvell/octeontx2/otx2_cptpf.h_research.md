# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptpf.h

## Purpose
This header defines the PF driver’s core state objects and exposes the PF mailbox and inline-LF entry points used across PF modules. It is the structural glue between PF probe logic, mailbox workers, engine-group management, VF tracking, and optional inline-IPsec LF ownership.

## Important APIs/data structures
- `struct otx2_cptvf_info`: PF-side record for one VF, including its mailbox work item, VF PCI device pointer, VF id, and interrupt bit index.
- `struct cptpf_flr_work`: workqueue payload for deferred VF FLR handling.
- `struct otx2_cptpf_dev`: main PF device state.
  - Hardware mappings: `reg_base`, `afpf_mbox_base`, `vfpf_mbox_base`.
  - Device ownership: `pdev`, `pf_id`, `max_vfs`, `enabled_vfs`, `has_cpt1`.
  - VF array: `vf[OTX2_CPT_MAX_VFS_NUM]`.
  - Engine/microcode state: `eng_grps`, `eng_caps`, `is_eng_caps_discovered`.
  - LF ownership: `lfs`, `cpt1_lfs`.
  - Mailboxes/workqueues: `afpf_mbox`, `afpf_mbox_up`, `vfpf_mbox`, and their workers/WQs.
  - Serialization: `mutex lock`.
  - Runtime knobs: `sso_pf_func_ovrd`, `kvf_limits`, `rsrc_req_blkaddr`.
- Public entry points: PF mailbox IRQ handlers/workers and `otx2_inline_cptlf_setup()` / `otx2_inline_cptlf_cleanup()`.

## Control flow
This file contains declarations rather than executable logic. Its control significance is the ownership model:
- `otx2_cptpf_dev` is created during PF probe and then shared across PF main, PF mailbox, and PF microcode code.
- `vf[]` entries are initialized during SR-IOV enable and then scheduled by VF mailbox interrupt handlers.
- `lfs` and `cpt1_lfs` allow PF code to own inline-IPsec LFs independently of VF-owned crypto LFs.

## Dependencies
- Includes `otx2_cpt_common.h`, `otx2_cptpf_ucode.h`, and `otx2_cptlf.h`.
- Depends on mailbox/workqueue/kernel PCI types from those headers.

## Integration points
- `otx2_cptpf_main.c` populates and tears down `struct otx2_cptpf_dev`.
- `otx2_cptpf_mbox.c` consumes mailbox state, VF arrays, and inline-LF members.
- `otx2_cptpf_ucode.c` uses `eng_grps`, `eng_caps`, and PF mailbox state.
- Devlink integration hangs off the `dl` field.

## Risks
- This central struct spans probe, mailbox, SR-IOV, and microcode domains, so partial initialization order matters.
- Shared mailbox serialization is coarse-grained through `lock`; misuse could deadlock or interleave AF transactions incorrectly.
- Two LF sets (`lfs` and `cpt1_lfs`) plus `rsrc_req_blkaddr` make block-selection correctness important on dual-CPT devices.

## Test/build signals
- Build signal: PF main, PF mailbox, PF microcode, and devlink code all rely on this shape.
- Runtime signal: correct SR-IOV, VF mailbox service, inline-IPsec setup, and engine-group management all depend on these fields being initialized coherently.
