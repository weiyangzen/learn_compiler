# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptvf.h

## Purpose
This header defines the VF driver’s device object and its mailbox-facing entry points. It packages the VF’s register/memory mappings, owned LF set, PF/VF mailbox state, device capability cache, and the helper APIs the rest of the VF code uses during probe and runtime negotiation with the PF.

## Important APIs/data structures
- `struct otx2_cptvf_dev`:
  - register space and mailbox mappings: `reg_base`, `pfvf_mbox_base`,
  - device handle: `pdev`,
  - owned LF set: `lfs`,
  - negotiated identity: `vf_id`, `blkaddr`,
  - PF/VF mailbox state: `pfvf_mbox`, `pfvf_mbox_work`, `pfvf_mbox_wq`,
  - bounce buffer: `bbuf_base`,
  - capability flags and engine capability cache: `cap_flag`, `eng_caps`.
- Public entry points:
  - `otx2_cptvf_pfvf_mbox_intr()`
  - `otx2_cptvf_pfvf_mbox_handler()`
  - `otx2_cptvf_send_eng_grp_num_msg()`
  - `otx2_cptvf_send_kvf_limits_msg()`
  - `otx2_cpt_mbox_bbuf_init()`
  - `otx2_cptvf_send_caps_msg()`

## Control flow
This header is declarative. The intended VF flow is:
- probe allocates `struct otx2_cptvf_dev`,
- mailbox init sets up `pfvf_mbox` and bounce buffering,
- mailbox message helpers negotiate VF id, engine-group numbers, limits, and capabilities,
- `lfs` is then initialized for actual crypto work.

## Dependencies
- Includes `mbox.h` and `otx2_cptlf.h`.
- Depends on shared LF state and mailbox definitions from those headers.

## Integration points
- `otx2_cptvf_main.c` owns the probe/remove flow and fills this structure.
- `otx2_cptvf_mbox.c` uses the mailbox fields and updates negotiation outputs in `lfs` and `eng_caps`.
- `otx2_cptvf_reqmgr.c` and `otx2_cptvf_algs.c` indirectly depend on `lfs` and `eng_caps`.

## Risks
- The VF caches negotiated engine capability words in `eng_caps`; if mailbox negotiation fails or responses are stale, later hardware-op selection can be wrong.
- `bbuf_base` changes where the mailbox code composes messages, so its setup must remain consistent with mailbox reset/sync logic.

## Test/build signals
- Build signal: VF main, VF mailbox, and algorithm code all require this structure shape.
- Runtime signal: successful VF probe requires `vf_id`, engine groups, limits, and capabilities to be filled through this object.
