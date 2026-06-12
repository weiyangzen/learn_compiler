# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_cfg_regs.h

## Purpose
- Auto-generated register map for the `TPC4_CFG` block, labeled as prototype `TPC`.
- Provides the full software-visible programming surface for a Goya tensor processor core: tensor descriptors, kernel image pointers, thread-index geometry, execution control, status, interrupt control, and MBIST hooks.

## Important APIs/Data Structures
- Exported interface is 432 `#define mmTPC4_CFG_*` address macros.
- Kernel tensor descriptors cover `KERNEL_TENSOR_0` through `KERNEL_TENSOR_7`, each with base address, padding, config, and five dimension size/stride/base-offset triplets.
- Execution payload registers include `KERNEL_KERNEL_BASE_ADDRESS_*`, `KERNEL_TID_BASE_DIM_*`, `KERNEL_TID_SIZE_DIM_*`, `KERNEL_SRF_0..31`, `KERNEL_KERNEL_CONFIG`, and `KERNEL_SYNC_OBJECT_MESSAGE`.
- Core execution/control registers include `TBUF_BASE_ADDR_*`, `SEMAPHORE`, `VFLAGS`, `SFLAGS`, `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, `TPC_INTR_CAUSE`, `TPC_INTR_MASK`, `TSB_CONFIG`, and MSS/I-cache/SM base-address configuration.
- A second mirrored programming bank exists under `QM_TENSOR_*`, `QM_KERNEL_*`, `QM_TID_*`, `QM_SRF_*`, `QM_KERNEL_CONFIG`, and `QM_SYNC_OBJECT_MESSAGE`, implying queue-manager-fed launch state separate from direct kernel state.
- Bus/user and manufacturing-test hooks appear through `ARUSER`, `AWUSER`, `FUNC_MBIST_CNTRL`, `FUNC_MBIST_PAT`, and `FUNC_MBIST_MEM_0..9`.

## Control Flow
- The header is declarative, but the register families reveal the intended launch flow.
- Software first lays out tensor descriptors and scalar register-file values, then points the core at kernel code and thread-index dimensions, then arms execution via `TPC_CMD` and `TPC_EXECUTE`.
- Status, interrupts, flags, semaphore state, and stall controls provide the observation and synchronization loop after launch.
- The duplicated `QM_*` bank suggests an alternate path where queue-managed work populates the same class of state before execution rather than direct register-by-register programming.

## Dependencies
- Depends only on preprocessor inclusion at compile time.
- Runtime consumers need field encodings, MMIO helpers, kernel image management, descriptor-building code, and queue-manager coordination not defined here.
- The file pairs naturally with `goya.h` for device-level constants such as TPC count and memory-region sizes.

## Integration Points
- Integrates directly with TPC4 kernel-dispatch code, tensor-layout builders, and interrupt/error handling for this compute engine.
- The existence of `GOYA_ASYNC_EVENT_ID_TPC4_CMDQ`, `...TPC4_QM`, `...TPC4_ECC`, `...TPC4_DEC`, `...TPC4_BMON_SPMU`, and `...TPC4_KRN_ERR` in `goya_async_events.h` matches the control/status surfaces exposed here.
- The `QM_*` shadow bank ties this config block to `tpc4_qm_regs.h` and `tpc4_cmdq_regs.h`; together they form submission plus execution programming for the same engine.

## Risks
- This is a dense auto-generated map; off-by-one tensor-slot or dimension programming errors are easy and would produce malformed kernels rather than immediate compile failures.
- Separate direct and queue-managed banks increase the risk of stale state if software updates one path but executes through the other.
- `TPC_STALL`, interrupt mask/cause, and semaphore registers are concurrency-sensitive; incorrect ordering can produce hangs that look like compute bugs.
- MBIST and low-level bus-user controls are not ordinary runtime knobs and should be isolated from normal dispatch paths.

## Test/Build Signals
- Build-time signal is limited to successful macro resolution and inclusion.
- Practical validation requires hardware execution: descriptor programming, kernel launch, status/interrupt observation, and queue-managed launch coverage.
- Useful regression signals would include successful compile of code referencing tensor and control macros, plus runtime smoke tests that exercise direct launch, QM-backed launch, and interrupt-driven completion.
