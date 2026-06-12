# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_qm_regs.h

## Purpose
This auto-generated header assigns MMIO addresses for the `DMA0_QM` queue-manager block on Gaudi. It maps the global control/status area plus the per-primary-queue, per-completion-queue, and command-processor register families used to drive DMA0 submission and completion traffic.

## Important APIs/data structures
- Global register addresses:
  - `mmDMA0_QM_GLBL_CFG0`, `GLBL_CFG1`, `GLBL_PROT`, `GLBL_ERR_CFG`
  - `mmDMA0_QM_GLBL_SECURE_PROPS_0..4`, `GLBL_NON_SECURE_PROPS_0..4`
  - `mmDMA0_QM_GLBL_STS0`, `GLBL_STS1_0..4`, `GLBL_MSG_EN_0..4`
- Primary queue arrays:
  - `mmDMA0_QM_PQ_BASE_LO_0..3`, `PQ_BASE_HI_0..3`
  - `PQ_SIZE_0..3`, `PQ_PI_0..3`, `PQ_CI_0..3`
  - `PQ_CFG0_0..3`, `PQ_CFG1_0..3`, `PQ_ARUSER_31_11_0..3`
  - `PQ_STS0_0..3`, `PQ_STS1_0..3`
- Completion queue arrays:
  - `mmDMA0_QM_CQ_CFG0_0..4`, `CQ_CFG1_0..4`, `CQ_ARUSER_31_11_0..4`
  - `CQ_STS0_0..4`, `CQ_STS1_0..4`
  - `CQ_PTR_LO/HI_*`, `CQ_TSIZE_*`, `CQ_CTL_*`
  - `CQ_PTR_LO_STS_*`, `CQ_PTR_HI_STS_*`
- Additional registers further down the file cover CQ FIFO counters, push registers, CP message bases, LDMA offset programming, CP barrier/debug state, and buffer readback windows.

## Control flow
- The file is an address table with no executable flow.
- It implies a hardware usage pattern where software:
  - configures global queue-manager policy;
  - sets up four primary queues and five completion queues through repeated register arrays;
  - interacts with push, pointer, and status registers during submission and completion progression;
  - programs CP-local DMA and messaging behavior for command execution.

## Dependencies
- Meant to be used together with `dma0_qm_masks.h`, which supplies the field meanings for values written to these addresses.
- Related at a higher level to common queue-format headers such as `qman_if.h`.

## Integration points
- Included by Gaudi DMA0 queue-manager initialization, command-submission, and debug code.
- Bridges generic queue payload definitions to the actual DMA0 queue-manager MMIO aperture.
- The repeated numbered register families make it suitable for loops over PQ/CQ indices in runtime code, even though the header itself is unrolled.

## Risks
- The register families are manually consumed but numerically expanded here; off-by-one index mistakes in callers are easy to make because the header does not abstract the arrays.
- There are more CQs than PQs in this block. Code that assumes symmetric queue counts may access the wrong register set.
- Since the file is generated, edits should not be made here; any necessary abstraction belongs in consuming code.

## Test/build signals
- Compile-time symbol failures will expose generator drift or mismatched include expectations.
- Runtime confidence comes from correct queue bring-up, advancing producer/consumer indices, sensible queue status registers, and functioning CP message/LDMA interactions.
- The explicit `_STS` and pointer-status registers provide good instrumentation targets for low-level queue-manager smoke tests.
