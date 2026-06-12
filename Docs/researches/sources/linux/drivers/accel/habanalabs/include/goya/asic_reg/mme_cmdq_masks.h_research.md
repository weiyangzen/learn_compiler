# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme_cmdq_masks.h

## Purpose
This auto-generated header defines bitfield shifts and masks for the `MME_CMDQ` block, identified as prototype `CMDQ`. It is the field-level companion to `mme_cmdq_regs.h`, allowing driver code to pack and unpack command-queue register values without using magic numbers.

## Important APIs/data structures
The file exports only `SHIFT` and `MASK` macros, grouped by register.

- `MME_CMDQ_GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_STS*`: top-level enable/stop/flush, protection, error-reporting, and status fields for PQF/CQF/CP/DMA sub-engines.
- `MME_CMDQ_GLBL_SECURE_PROPS` and `NON_SECURE_PROPS`: ASID and `MMBP` tagging for secure vs non-secure traffic.
- `MME_CMDQ_CQ_*`: completion queue credit limits, pointer/size/control programming, rate limiting, FIFO count, and status bits such as `CQ_BUSY`.
- `MME_CMDQ_CP_MSG_BASE*`: base addresses for command-processor message slots.
- `MME_CMDQ_CP_LDMA_*`: embedded DMA command offsets for source, destination, size, and commit.
- `MME_CMDQ_CP_FENCE*` and `CP_STS`: fence counters, read-data increments, in-flight message count, readiness bits, software stop, and fence progress.
- `MME_CMDQ_CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, `CP_DBG_0`: current instruction tracing and barrier/debug control.
- `MME_CMDQ_CQ_BUF_*`: direct access to CQ buffer address/data windows.

## Control flow
The header has no executable logic. The implied control flow in callers is:

1. Compose register values using `SHIFT`/`MASK` pairs.
2. Write those values to the corresponding addresses from `mme_cmdq_regs.h`.
3. Poll or decode status/error registers using the same masks.
4. Coordinate CQ and CP progress using fence and in-flight state fields.

## Dependencies
- Tight semantic dependency on `mme_cmdq_regs.h`, which provides the register addresses for these fields.
- MMIO helper code elsewhere in the driver.
- Hardware behavior of the `CMDQ` prototype block, especially PQF/CQF/CP/DMA subcomponents.

## Integration points
- Used by any code configuring the MME command queue front end, completion queue, command processor, or embedded DMA path.
- Closely parallels `mme_qm_masks.h`; many field names are structurally identical, suggesting shared queue-management IP with a command-queue-specific address map.
- Likely exercised during queue initialization, command submission, interrupt/error handling, and fence synchronization.

## Risks
- Incorrect mask usage can corrupt multiple sub-engine controls because many global registers multiplex PQF/CQF/CP/DMA bits.
- The header contains no helper macros for field packing, so callers must still shift and combine values correctly.
- Because it is auto-generated, manual fixes to semantics or typos would not persist.
- Similarity to `mme_qm_masks.h` can cause accidental cross-use of the wrong register map if address headers are mixed.

## Test/build signals
- Build signal: code referencing the declared field macros compiles cleanly.
- Runtime signal: queue startup, stop/flush operations, CQ credit accounting, and fence progress provide indirect validation.
- Error/status bits such as `GLBL_STS1`, `CQ_STS1`, and `CP_STS` are the main self-check surfaces exposed by this header.
