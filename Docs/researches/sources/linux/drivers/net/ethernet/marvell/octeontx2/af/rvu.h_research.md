# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu.h

## Purpose

This header is the central private interface for the OcteonTX2/CN10K RVU Admin Function driver. It defines PCI identifiers, PF/VF encoding helpers, hardware resource state, per-function state, mailbox/workqueue state, firmware data layout, silicon capability helpers, MMIO accessors, channel helpers, and cross-file function prototypes.

## Important APIs/Data Structures

- `rvu_make_pcifunc()`, `rvu_get_pf()`, `is_vf()`, `is_pffunc_af()`, and `rvu_pcifunc_pf_mask()` encode and decode PF/VF identities for OcteonTX2 and CN20K formats.
- `struct rsrc_bmap`, `struct rvu_block`, `struct rvu_pfvf`, `struct nix_hw`, `struct rvu_hwinfo`, and `struct rvu` model resource allocation, block-level LF mappings, PF/VF state, NIX state, global hardware capabilities, and top-level driver state.
- `struct mbox_wq_info`, `struct rvu_work`, `struct rvu_irq_data`, and `struct mbox_ops` define mailbox and interrupt workqueue plumbing.
- `struct rvu_fwdata` mirrors firmware-provided shared data, including MAC addresses, clocks, MCAM memory, MSI-X base, PTP external-clock options, channel data, alternate-AF notification state, and CGX LMAC firmware data.
- Inline MMIO helpers `rvu_write64()`, `rvu_read64()`, `rvupf_write64()`, `rvupf_read64()`, and `rvu_bar2_sel_write64()` centralize register access.
- Silicon helpers such as `is_rvu_otx2()`, `is_cn10kb()`, `is_cnf10ka_a0()`, `is_cgx_mapped_to_nix()`, and `is_rvu_supports_nix1()` gate revision-specific behavior.

## Control Flow

- `rvu.c` includes this header to allocate and populate `struct rvu`, set up hardware blocks, process mailboxes, and register interrupts.
- Other AF files include this header to use common state, mailbox handler declarations, MMIO helpers, resource helpers, and subsystem prototypes.
- The `MBOX_MESSAGES` macro expansion declares all mailbox handler prototypes with the `rvu_mbox_handler_*` naming convention.
- Channel helpers compute CGX/LBK/SDP/CPT channel numbers either with legacy fixed macros or programmable channel bases set by CN10K support code.

## Dependencies

- Linux PCI, devlink, and Marvell silicon detection APIs.
- Local headers `rvu_struct.h`, `rvu_devlink.h`, `common.h`, `mbox.h`, `npc.h`, `rvu_reg.h`, and `ptp.h`.
- Types and constants from NIX, NPC, CGX, CPT, MCS, SDP, switch, representor, and CN20K support are referenced through prototypes and struct members.

## Integration Points

- Every listed implementation file in this work item depends on `rvu.h` either directly or indirectly.
- `ptp.c` is linked through `struct ptp *rvu->ptp` and PTP declarations.
- `rvu_cgx.c` uses PF/CGX mapping fields, mailbox declarations, MAC permission helpers, and NIX/NPC integration prototypes.
- `rvu_cn10k.c` uses top-level RVU state, PF/VF helpers, programmable channel fields, and per-PFVF LMT save fields.
- External subsystem files rely on the prototypes here to attach/detach resources, manipulate NPC rules, manage NIX/NPA/CPT state, and publish debug/devlink interfaces.

## Risks

- `struct rvu_fwdata` has a firmware ABI constraint and explicitly warns not to add fields below the CGX firmware-data union. Layout changes can break firmware compatibility.
- PF/VF encoding differs on CN20K; using OcteonTX2 masks/shifts unconditionally would corrupt identity mapping.
- The central `struct rvu` aggregates many subsystem locks and queues. Lock ordering and ownership must be understood before adding cross-subsystem operations.
- Inline MMIO helpers assume valid mapped BARs and block numbers; callers must validate block implementation and offsets before use.
- Many prototypes expose cross-file internals, so changes in one subsystem can easily affect mailbox handlers or FLR cleanup elsewhere.

## Test/Build Signals

- Build signal: all AF source files should compile against this header without incomplete type or conflicting prototype errors.
- ABI signal: firmware data validation in `rvu.c` should continue to pass for supported firmware versions.
- Runtime signal: PF/VF identity helpers should produce correct mailbox source identities, resource mappings, and MSI-X assignments on both OcteonTX2/CN10K and CN20K paths.
- Feature signal: silicon capability helpers should gate PTP, NIX1, programmable channels, per-PF mailbox registers, and CGX-to-NIX connectivity correctly.
