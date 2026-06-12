# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cpt_common.h

## Purpose
Defines shared OcteonTX2/CN10K CPT constants, mailbox message formats, capability flags, platform-detection helpers, register accessor helpers, and exported mailbox utility prototypes used across PF, VF, and common code.

## Important APIs/Data Structures
- Capability and topology macros include `OTX2_CPT_MAX_VFS_NUM`, `OTX2_CPT_RVU_FUNC_ADDR_S`, `OTX2_CPT_RVU_PFFUNC`, `CN10K_MBOX`, and `CN10K_LMTST`.
- `enum otx2_cpt_eng_type` adds IE engines on top of AE/SE types.
- Mailbox payload structures include `struct otx2_cpt_rx_inline_lf_cfg`, `struct otx2_cpt_egrp_num_msg/rsp`, `struct otx2_cpt_kvf_limits_msg/rsp`, and `struct otx2_cpt_caps_msg/rsp`.
- `union otx2_cpt_eng_caps` stores per-engine-type hardware feature bits.
- Inline helpers include `otx2_cpt_write64()`, `otx2_cpt_read64()`, platform-detection predicates, and capability/feature checks.

## Control Flow
- This header is mostly declarative, but the inline helpers determine platform-dependent control flow in PF/VF/common code.
- Capability flags set here decide whether CN10K mailbox extensions or LMTST send paths are used later.

## Dependencies
- Includes RVU and mailbox headers from the OcteonTX2 AF stack plus the CPT hardware types header.
- Depends on PCI revision and subsystem IDs for platform predicates.

## Integration Points
- This is the shared protocol and platform-detection layer for the entire OcteonTX2 CPT stack.
- Devlink, PF, VF, and common hardware helpers all depend on the message and capability definitions here.

## Risks
- Platform feature detection is encoded in inline predicates; mistakes here would select the wrong mailbox protocol or send path for a whole hardware family.
- The header mixes shared protocol structs with low-level platform checks, so unrelated changes can impact wide portions of the driver.

## Test/Build Signals
- Build signal: broad compile fan-out across OcteonTX2 CPT sources.
- Runtime signals include correct platform capability flag setup, valid AF mailbox requests, and correct register addressing through `otx2_cpt_write64/read64`.
