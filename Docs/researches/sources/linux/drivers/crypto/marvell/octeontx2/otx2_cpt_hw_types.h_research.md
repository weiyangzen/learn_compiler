# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cpt_hw_types.h

## Purpose
This header is the local hardware contract for the OcteonTX2/CN10K CPT driver family. It defines PCI IDs, register offsets, interrupt vector numbering, completion codes, and the packed instruction/result/register-layout unions that the PF, VF, LF, mailbox, and request-manager code all use to talk to CPT hardware.

## Important APIs/data structures
- `OTX2_CPT_PCI_PF_DEVICE_ID`, `OTX2_CPT_PCI_VF_DEVICE_ID`, `CN10K_CPT_PCI_*`: identify supported PF/VF devices during probe.
- PF/LF/VF register offset macros such as `OTX2_CPT_PF_*`, `OTX2_CPT_LF_*`, `OTX2_RVU_VF_*`: used by the runtime code to read/write queue state, interrupts, mailbox state, and engine control registers.
- `enum otx2_cpt_ucode_comp_code_e`: microcode-specific status values, especially `OTX2_CPT_UCC_SUCCESS` and SG-related errors.
- `enum otx2_cpt_comp_e`: hardware completion status values consumed by request post-processing.
- `union otx2_cpt_inst_s`: exact 8-word CPT instruction format, including result pointer, group/tag routing, and engine instruction words `ei0..ei3`.
- `union otx2_cpt_res_s`: exact 16-byte completion/result layout with CN9K and CN10K interpretations.
- Register-layout unions such as `union otx2_cptx_af_constants1`, `union otx2_cptx_lf_misc_int`, `union otx2_cptx_lf_ctl`, `union otx2_cptx_lf_done_wait`, `union otx2_cptx_lf_inprog`, `union otx2_cptx_lf_q_base`, `union otx2_cptx_lf_q_size`, and `union otx2_cptx_af_lf_ctrl`.

## Control flow
This file contains no executable control flow. Its role is to stabilize bitfield interpretation so that callers can:
- build instructions in `union otx2_cpt_inst_s`,
- poll/interpret completions via `union otx2_cpt_res_s`,
- configure LF queue state through `otx2_cptx_lf_*` unions, and
- configure AF-visible LF policy through `otx2_cptx_af_lf_ctrl`.

## Dependencies
- Includes only `<linux/types.h>`.
- Assumes kernel bit helpers like `BIT()` and `BIT_ULL()` are already available through includers.
- Encodes both CN9K and CN10K result layouts, so higher layers need device-specific interpretation.

## Integration points
- `otx2_cptlf.h` and `otx2_cptlf.c` use the LF register offsets and queue-control unions.
- `otx2_cpt_reqmgr.h` and `otx2_cptvf_reqmgr.c` use the completion enums and instruction/result unions.
- `otx2_cptpf_main.c`, `otx2_cptpf_mbox.c`, and `otx2_cptpf_ucode.c` use PF register offsets and AF/LF control unions.
- PF/VF probe tables use the PCI device IDs defined here.

## Risks
- Bitfield layouts are architecture-sensitive; incorrect endianness assumptions would corrupt instructions or decode the wrong status bits.
- The CN9K/CN10K split in `union otx2_cpt_res_s` means callers must choose the right accessor logic.
- Offset macros are untyped constants; mixing PF/LF/VF spaces or wrong block addresses would silently target the wrong registers.

## Test/build signals
- This header must compile cleanly wherever PF/VF/LF code includes it.
- Runtime validation comes indirectly from successful probe, queue initialization, interrupt handling, mailbox traffic, and correct completion-code decoding in request processing.
