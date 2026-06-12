# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx9.asm

## Purpose

This file implements the gfx9-family KFD CWSR trap handler for Vega, Arcturus, Aldebaran, GC 9.4.3, and GC 9.5.0 variants. It saves and restores wave execution state for preemption, handles non-CWSR traps by delegating to a second-level trap handler, and carries generation-specific workarounds for XNACK, SQC store acknowledgement, single-step debug traps, ACCVGPRs, and larger LDS encodings.

## Important APIs/Data Structures

- ASIC family selectors define compile-time variants: `CHIP_VEGAM`, `CHIP_ARCTURUS`, `CHIP_ALDEBARAN`, `CHIP_GC_9_4_3`, and `CHIP_GC_9_5_0`.
- Entry and major labels: `L_SKIP_RESTORE`, `L_FETCH_2ND_TRAP`, `L_SAVE`, `L_SAVE_LDS`, `L_SAVE_VGPR`, `L_SAVE_ACCVGPR_*`, `L_RESTORE`, `L_RESTORE_LDS`, `L_RESTORE_VGPR`, `L_RESTORE_ACCVGPR_*`, and `L_RESTORE_HWREG`.
- Status/trap fields include `SQ_WAVE_STATUS_HALT_MASK`, `SQ_WAVE_STATUS_ALLOW_REPLAY_MASK`, `SQ_WAVE_STATUS_ECC_ERR_MASK`, `SQ_WAVE_TRAPSTS_*`, `S_SAVE_PC_HI_TRAP_ID_MASK`, and `S_SAVE_PC_HI_HT_MASK`.
- Save area layout includes VGPR, SGPR, HWREG, trap-temporary, LDS, and optionally ACCVGPR regions. `get_vgpr_size_bytes`, `get_sgpr_size_bytes`, `get_lds_size_bytes`, `get_num_arch_vgprs`, and `get_num_acc_vgprs` compute the variable portions.
- Helper functions include `write_hwreg_to_mem`, `write_16sgpr_to_mem`, `read_hwreg_from_mem`, `write_vgprs_to_mem_with_sqc`, `ack_sqc_store_workaround`, `set_status_without_spi_prio`, `save_and_clear_ib_sts`, and `restore_ib_sts`.

## Control Flow

Normal entry branches to `L_SKIP_RESTORE`; the restore entry branches to `L_RESTORE`. On trap entry the handler snapshots `STATUS`, clears SPI priority and ECC error bits, and reads `TRAPSTS`.

If the wave is halted, host traps are routed to the second-level trap path, while CWSR waits for `SAVECTX`. If halted without a relevant trap or save bit, it sleeps and polls to avoid interrupt storms. If not halted, the handler checks non-maskable exceptions, debugger events, maskable exceptions enabled by `MODE.EXCP_EN`, trap ID, and a single-step workaround before falling through to `L_SAVE`.

`L_FETCH_2ND_TRAP` preserves IB replay state, obtains TMA, sign-extends it, loads debug-trap enable data plus second-level TBA/TMA, and jumps to the second-level handler if set. Without a second-level handler, it halts non-trap exceptions to avoid re-entry, advances past trap instructions, restores IB state and status, then returns with `s_rfe_b64`.

`L_SAVE` masks PC high bits, clears `SAVECTX`, saves and clears IB replay state, sends `MSG_SAVEWAVE`, waits for SPI to supply the save address, and saves trap temporaries. It then writes HW registers, SGPRs, LDS, architecture VGPRs, and for Arcturus/Aldebaran-class chips ACCVGPRs. Store paths can use SQC stores when safe or TCP buffer stores when XNACK/error workarounds require them.

`L_RESTORE` reverses the layout: it restores LDS, VGPRs, optional ACCVGPRs, SGPRs, HW registers, trap temporaries, IB replay state, `STATUS`, and returns to the saved PC with `s_rfe_b64`. A barrier before return ensures LDS readiness for the workgroup.

## Dependencies

- AMD gfx9 shader assembly, `sp3`, and the C preprocessor macro `ASIC_FAMILY`.
- Hardware registers for status, trap status, mode, IB state, TMA/TBA, GPR allocation, and LDS allocation.
- SPI save-wave messaging and a kernel-defined save-memory layout.
- Debug trap integration through second-level TBA/TMA, debug enabled flag, and trap-temporary fields.
- GFX9 memory model differences selected by `VMEM_MODIFIERS`: older targets use `slc:1 glc:1`, while GC 9.4.3+ use `sc0:1 nt:1`.

## Integration Points

- KFD preemption and queue scheduling depend on this blob to serialize wavefronts for gfx9-generation GPUs.
- Debugger trap dispatch integrates through the second-level trap load and trap ID/host-trap handling.
- XNACK replay and debugger single-step state integrate through `IB_STS`, PC high metadata bits, and `TTMP_DEBUG_TRAP_ENABLED_MASK`.
- Matrix/AI hardware variants integrate through the optional ACCVGPR save/restore loops gated by Arcturus/Aldebaran family checks.

## Risks

- ASIC conditionals alter register allocation, LDS granularity, memory modifiers, ACCVGPR handling, and VGPR allocation fields. A change tested on one gfx9 target can break another.
- The SQC/TCP store split is tied to XNACK and store-failure workarounds. Simplifying store paths can revive known corruption risks.
- `TRAPSTS.SAVECTX` is restored in pieces to avoid overwriting a concurrent external save. Whole-register restore would be unsafe.
- Trap temporaries are saved at fixed offsets after VGPR/SGPR data. Offset changes must remain compatible with restore and SPI/debug assumptions.
- PC high metadata is reused for trap ID, host-trap bit, and IB replay state; incorrect masking can affect both trap return and replay.

## Test/Build Signals

- Header build commands cover the intended variants: `gfx9`, `arcturus`, `aldebaran`, `gc_9_4_3`, and `gc_9_5_0`, each via `cpp -DASIC_FAMILY=...` followed by `sp3 ... -hex`.
- Compile-time validation should exercise every family define because several paths are hidden by preprocessor checks.
- Runtime validation should include CWSR save/restore, second-level traps, debugger single-step, XNACK replay, ACCVGPR workloads on supported ASICs, and LDS preservation across preemption.
