# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/mme2_ctrl_regs.h

## Purpose
This header is an auto-generated MMIO register map for the Gaudi `MME2_CTRL` block. It provides the fixed register addresses a driver needs in order to program one Matrix Math Engine control instance, including descriptor payloads, tensor geometry, address generation units, interrupt handling, protection, and shadow descriptor banks.

## Important APIs/Data Structures
The file exposes a single API shape: `#define` constants mapping symbolic register names to absolute offsets.

Key register families:
- `mmMME2_CTRL_ARCH_*`: the primary descriptor/programming image for one MME submission.
- `mmMME2_CTRL_ARCH_TENSOR_{S,L,O}_*`: per-tensor valid-element, loop-stride, ROI-size, and spatial-stride registers for source, local/weight, and output tensors.
- `mmMME2_CTRL_ARCH_AGU_*`: address-generation parameters, split between `S`, `L_LOCAL`, `L_REMOTE`, `O_LOCAL`, and `O_REMOTE`.
- `mmMME2_CTRL_ARCH_DESC_*`: descriptor metadata such as repeat, rate limiting, sync-object addresses/data, performance events, padding values, metadata AGU fields, and PCU saturation.
- `mmMME2_CTRL_SHADOW_{0..3}_*`: four shadow copies of the same descriptor layout, each with the same tensor/AGU/descriptor structure as `ARCH_*`.
- `mmMME2_CTRL_STATUS1`, `RESET`, `QM_STALL`, `INTR_CAUSE`, `INTR_MASK`, `LOG_SHADOW`: runtime control/status registers outside the descriptor image.
- `mmMME2_CTRL_PCU_*`: rate-limiter and dummy-data registers for the processing/control unit.
- `mmMME2_CTRL_SYNC_OBJECT_FIFO_TH`, `PROT`, `CS_DBG_*`, `TE_CLOSE_CGATE`, `AGU_SM_*`, `EZSYNC_OUT_CREDIT`, `QM_SLV_LBW_CLK_EN`: integration and debug controls.

The naming scheme is itself a data structure. Register suffixes encode:
- tensor role: `S`, `L`, `O`
- memory locality: `LOCAL`, `REMOTE`
- banking: `ARCH` vs `SHADOW_n`
- split address width: `LOW` and `HIGH`
- vectorized dimensions: numbered lanes like `_0` through `_4`

## Control Flow
The implied programming flow is:
1. Software writes base addresses, headers, convolution dimensions, iteration counts, tensor extents, and AGU offsets into either the live `ARCH_*` bank or one of the `SHADOW_n_*` banks.
2. Descriptor-side metadata is filled in, including sync-object targets, padding values, performance-event selections, and PCU saturation/rate-limiter state.
3. Runtime control registers such as `RESET`, `QM_STALL`, `PROT`, and interrupt mask settings are adjusted around submission.
4. Hardware consumes the programmed bank, updates status registers, and may signal via `INTR_CAUSE`.
5. Software polls or services status/interrupt registers, and can switch or inspect shadow banks through `LOG_SHADOW` and the shadow register windows.

Because the shadow banks replicate the main descriptor layout, the block appears designed for preloading multiple MME jobs or contexts and then switching/consuming them with minimal reprogramming.

## Dependencies
This header has no functions, types, or inline helpers. Its only dependency is the C preprocessor and inclusion by driver code that performs MMIO reads/writes.

Within the listed source set, its closest conceptual dependency is `mme2_qm_regs.h`, because the control block defines the payload executed by the associated queue manager.

## Integration Points
- Queue-manager coordination: `QM_STALL` and `QM_SLV_LBW_CLK_EN` indicate direct coupling to the MME queue-manager path.
- Synchronization: `*_SYNC_OBJECT_*`, `SYNC_OBJECT_FIFO_TH`, and `EZSYNC_OUT_CREDIT` show integration with external synchronization/event machinery.
- Memory pathing: split `LOCAL`/`REMOTE` AGU registers indicate integration with different memory domains or routing paths.
- Performance/debug: `PERF_EVT_*`, `CS_DBG_*`, and `AGU_SM_*` expose observability hooks that higher-level driver code can sample during bring-up or fault handling.
- Protection/error isolation: `PROT` and interrupt registers are the block’s boundary with security and fault-management logic.

## Risks
- High programming density: the register file is large and repetitive, so off-by-one bank or tensor-role mistakes are plausible.
- Address split hazards: every 64-bit address is split into `LOW` and `HIGH` registers, which raises ordering and consistency risks.
- Local/remote ambiguity: many AGU and descriptor fields exist in both local and remote variants; mixing them would produce silent misrouting.
- Shadow-bank confusion: `ARCH_*` and `SHADOW_n_*` have nearly identical names, increasing the risk of writing the wrong bank.
- Generated-file drift: since the file is auto-generated, manual assumptions about contiguous ranges or semantic grouping can break if generation changes.

## Test/Build Signals
- Build signal: this file is declarative only; successful compilation mainly proves the header path and macro names remain valid for including code.
- Static consistency signal: addresses are monotonically increasing within each bank and the shadow windows mirror the `ARCH_*` layout, which is a strong sign of generator regularity.
- Review signal: duplicated shadow-bank structure can be mechanically diffed against `ARCH_*` to detect generator corruption.
- Runtime signal: the presence of `STATUS1`, `INTR_CAUSE`, `INTR_MASK`, `CS_DBG_*`, and `AGU_SM_*` indicates the driver is expected to validate programming through polling, interrupt servicing, and debug capture rather than through compile-time tests.
