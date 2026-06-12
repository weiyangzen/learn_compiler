# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptlf.h

## Purpose
This header defines the shared LF abstraction used by both PF and VF code: queue sizing constants, per-LF/per-LF-set structures, hardware-ops dispatch, local LMT metadata, and the inline queue manipulation routines that touch LF CSRs and build CPT instructions.

## Important APIs/data structures
- Queue sizing macros such as `OTX2_CPT_INST_QLEN_MSGS`, `OTX2_CPT_INST_QLEN_BYTES`, `OTX2_CPT_INST_GRP_QLEN_BYTES`, and `OTX2_CPT_INST_Q_ALIGNMENT`.
- `struct otx2_cpt_inst_queue`: coherent queue memory and DMA address tracking.
- `struct otx2_cptlf_info`: one CPT LF, including LMT address, IRQ state, instruction queue, pending queue, and tasklet work item.
- `struct cpt_hw_ops`: hardware-specific dispatch table for command submit, completion decode, microcode completion decode, and SG-info creation.
- `struct otx2_cptlfs_info`: whole LF bundle attached to one PF/VF, including mailbox, block address, engine-group assignments, limits, and state.
- Inline allocation/teardown helpers: `otx2_cpt_alloc_instruction_queues()`, `otx2_cpt_free_instruction_queues()`.
- Inline CSR helpers: queue base/size programming, queue disable/enable, context FLR flush enable, instruction fill, command send, state query, and device-info setup.
- Public APIs declared here: `otx2_cptlf_init()`, `otx2_cptlf_shutdown()`, IRQ registration helpers, and IRQ affinity helpers.

## Control flow
- Callers populate `struct otx2_cptlfs_info` with `otx2_cptlf_set_dev_info()`, then invoke `otx2_cptlf_init()` from the `.c` file.
- Inline queue helpers allocate coherent memory sized for queue data, flow-control area, group queue, and alignment padding, then compute aligned virtual/DMA pointers.
- `otx2_cpt_fill_inst()` converts `struct otx2_cpt_iq_command` into the packed `union otx2_cpt_inst_s`.
- `otx2_cpt_send_cmd()` performs the LMT copy plus `otx2_lmt_flush()` retry loop that actually doorbells hardware.
- Queue enable/disable helpers manipulate `OTX2_CPT_LF_CTL` and `OTX2_CPT_LF_INPROG`, with the disable path polling for queue quiescence and issuing LF reset mailbox requests.

## Dependencies
- Pulls in Marvell TX2 asm/LMT support, bitfield helpers, mailbox definitions, RVU definitions, common CPT types, and request-manager types.
- Expects platform-specific helpers such as `is_dev_cn10kb()` and `otx2_lmt_flush()` from transitive headers.

## Integration points
- PF and VF main code both store `struct otx2_cptlfs_info` instances and invoke these helpers.
- VF request submission uses `cpt_hw_ops->send_cmd`, `cpt_get_compcode`, and `cpt_sg_info_create`.
- PF inline-IPsec and PF capability-discovery flows also reuse the same LF abstraction.

## Risks
- Queue sizing intentionally overprovisions for the LDWB erratum; changing constants without understanding that workaround could reintroduce queue corruption.
- Inline helpers directly touch registers and DMA memory, so misuse from callers bypasses higher-level validation.
- The hardware-ops table is required for correct result decoding and SG formatting; leaving it partially initialized would break request handling.

## Test/build signals
- Build signal: this header is a central dependency of PF, VF, algorithms, and request-manager code.
- Runtime signal: successful queue allocation, LMT submission, and clean queue quiesce are all mediated by these definitions.
