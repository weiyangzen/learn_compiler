# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_ctrl_regs.h

## Purpose
This auto-generated header defines the memory-mapped register layout for the Gaudi `MME0_CTRL` block. It describes how software programs one MME engine's execution descriptor, command/control state, interrupt/status state, rate-limiter knobs, debug counters, and four shadow descriptor banks.

## Important APIs/data structures
There are no functions or structs; the interface is a dense macro register map. The major logical groups are:

- Primary architectural descriptor registers under `mmMME0_CTRL_ARCH_*`:
  - base addresses for tensors `S`, `L`, and `O`
  - convolution/header fields
  - iteration and loop controls
  - tensor valid-element, loop-stride, ROI-size, and spatial-stride arrays
  - AGU offsets for source/local/output local and remote addressing
  - descriptor metadata such as sync-object addresses, AXI user data, perf events, padding values, metadata AGU fields, and PCU rate-limiter saturation
- Runtime control/status registers:
  - `mmMME0_CTRL_CMD`
  - `mmMME0_CTRL_STATUS1`
  - `mmMME0_CTRL_RESET`
  - `mmMME0_CTRL_QM_STALL`
  - `mmMME0_CTRL_INTR_CAUSE`
  - `mmMME0_CTRL_INTR_MASK`
  - `mmMME0_CTRL_LOG_SHADOW`
- Flow-control and tuning registers:
  - `mmMME0_CTRL_SYNC_OBJECT_FIFO_TH`
  - `mmMME0_CTRL_EUS_ROLLUP_CNT_ADD`
  - `mmMME0_CTRL_PCU_RL_*`
  - `mmMME0_CTRL_EU_POWER_SAVE_DISABLE`
  - `mmMME0_CTRL_TE_CLOSE_CGATE`
  - `mmMME0_CTRL_EZSYNC_OUT_CREDIT`
  - `mmMME0_CTRL_QM_SLV_LBW_CLK_EN`
- Debug/diagnostic registers:
  - `mmMME0_CTRL_CS_DBG_BLOCK_ID`
  - `mmMME0_CTRL_CS_DBG_STATUS_DROP_CNT`
  - `mmMME0_CTRL_AGU_SM_INFLIGHT_CNTR`
  - `mmMME0_CTRL_AGU_SM_TOTAL_CNTR`
  - dummy-format registers for BF16/FP32 paths
- Shadow banks:
  - `mmMME0_CTRL_SHADOW_0_*`
  - `mmMME0_CTRL_SHADOW_1_*`
  - `mmMME0_CTRL_SHADOW_2_*`
  - `mmMME0_CTRL_SHADOW_3_*`

The repeated naming pattern is the effective data model: one full architectural descriptor image, then four alternate shadow copies that mirror nearly the entire descriptor schema.

## Control flow
The header itself has no executable control flow, but its register naming exposes the hardware programming flow:

1. Software prepares an MME descriptor by programming the `ARCH_*` register bank:
   - set base addresses for tensors `S`, `L`, and `O`
   - define tensor extents, loop strides, ROI sizes, and AGU offsets
   - configure descriptor side channels such as sync-object writes, AXI user metadata, perf events, and padding behavior
2. Software issues execution-related control through `mmMME0_CTRL_CMD`.
3. Runtime state is observed via `STATUS1`, interrupt registers, stall state, and AGU/debug counters.
4. PCU and sync-object thresholds tune pacing and synchronization.
5. Shadow banks hold alternate or queued descriptor images. `LOG_SHADOW` and shadow `STATUS` registers imply a pipeline where software can preload multiple descriptors and track which shadow context is active or completed.

The register organization strongly suggests double- or multi-buffered descriptor submission to keep the MME fed without rewriting the live bank for every launch.

## Dependencies
This header is standalone in syntax but semantically depends on:

- The Gaudi MME hardware contract that assigns meaning to each register offset.
- Driver code that knows how to compose tensor descriptors, loop nests, and AGU programming into these flat register arrays.
- Queue-manager and synchronization infrastructure, because the control block exposes `QM_STALL`, sync-object programming, and AXI user metadata that must align with external producer/consumer logic.

As an auto-generated file, it likely depends upstream on an ASIC database or RTL export process, though that generator is not present in the file itself.

## Integration points
Likely consumers in the habanalabs driver are:

- MME command submission code that converts higher-level tensor/convolution descriptors into register writes.
- Context-switch or scheduling code that uses shadow banks to stage multiple descriptor images.
- Interrupt and error paths that read `INTR_CAUSE`, `STATUS1`, and debug counters.
- Performance-tuning or bring-up code that touches PCU rate-limiter registers, EU power-save controls, and clock-gating toggles.
- Synchronization code that coordinates MME completions through the sync-object address/data fields.

This file also integrates conceptually with:

- `mme1_ctrl_regs.h`, which is the same schema at a different base region.
- `mme0_qm_regs.h` and `mme0_qm_masks.h`, which govern how work reaches the MME control block.

## Risks
- The interface is entirely raw offsets with no typed wrappers, so call sites can easily mix up similar fields like local vs remote AGU offsets or `S/L/O` tensor banks.
- The presence of four shadow banks means driver logic must track active-bank ownership carefully. Programming the wrong shadow or reading the wrong status register could corrupt queued work.
- Many arrays are index-suffixed (`_0` through `_4` or similar), which creates off-by-one and ordering risks when translating software tensor metadata into register writes.
- Registers like `DESC_DUMMY`, BF16/FP32 dummy values, and debug controls are poorly self-describing in isolation; misuse in production code could affect hardware behavior in non-obvious ways.
- Because the file is auto-generated and very large, reviewers are unlikely to inspect it deeply. Errors would more likely be detected only through runtime misbehavior.

## Test/build signals
- The header is marked auto-generated and protected by an include guard. That is a strong signal that source-of-truth validation happens elsewhere, not by hand review.
- The large repeated sections for `SHADOW_0` through `SHADOW_3` suggest generator consistency and make accidental manual drift less likely.
- There are no masks or helper macros here, only offsets. Correctness depends on downstream code writing appropriate values and widths.
- The near-identity with `mme1_ctrl_regs.h` is a useful sanity signal: only the block prefix and base address range differ, which implies a replicated hardware block design.
