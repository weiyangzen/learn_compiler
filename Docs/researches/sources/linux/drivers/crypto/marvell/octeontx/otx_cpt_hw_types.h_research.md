# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cpt_hw_types.h

## Purpose
Captures the OcteonTX CPT hardware programming model used by both PF and VF code. It defines device IDs, BAR layout, register offsets, completion codes, interrupt vectors, and the packed instruction/result/register union layouts that the software uses to program the hardware.

## Important APIs/Data Structures
- Register and device macros such as `OTX_CPT_PCI_*`, `OTX_CPT_PF_*`, and `OTX_CPT_VQX_*` define the MMIO interface.
- `enum otx_cpt_ucode_error_code_e` and `enum otx_cpt_comp_e` define completion and microcode error values consumed in request post-processing.
- `enum otx_cpt_vf_int_vec_e` defines the VF MSI-X vector layout.
- `union otx_cpt_inst_s` and `union otx_cpt_res_s` describe the hardware command and completion structures.
- Numerous register unions such as `union otx_cptx_pf_qx_ctl`, `union otx_cptx_vqx_done_wait`, and `union otx_cpt_error_code` provide bitfield accessors for PF/VF management code.

## Control Flow
- This header itself is declarative.
- PF and VF code use these unions to read, modify, and write register state and to compose request/completion structures.
- Request manager code relies on the instruction and result layouts to queue work and decode completion status.

## Dependencies
- Only depends on basic kernel types, but functionally underpins nearly every OcteonTX CPT source file.

## Integration Points
- PF initialization, mailbox handling, engine-group management, VF queue setup, request submission, and completion decoding all depend on this header.
- It is the hardware ABI for the whole OcteonTX CPT driver subset.

## Risks
- Bitfield definitions are architecture-sensitive; endian mistakes would break command encoding or completion parsing.
- Register offset mistakes here propagate silently into many files, making failures appear as runtime hardware faults.
- The header mixes PF control, VF control, and request-completion structures, so unrelated edits can have broad fallout.

## Test/Build Signals
- Build signal: compile consumers should fail quickly if unions or macros stop matching expected fields.
- Runtime signals include successful PF reset/probe, VF queue bring-up, valid mailbox interrupts, and sane completion/error decoding under load.
