# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx8.asm

## Purpose

This file is the VI/gfx8 compute shader trap handler used for CWSR context save and restore in AMD KFD. It distinguishes CWSR save traps from ordinary shader traps, delegates non-CWSR traps to a second-level trap handler when configured, and serializes/restores wave state into the SPI-provided save area.

The handler is assembled as a compute shader with `asic(VI)` and `type(CS)`. The header documents the expected build path through `sp3` with `PROJECT=vi`.

## Important APIs/Data Structures

- Entry labels: `L_SKIP_RESTORE`, `L_JUMP_TO_RESTORE`, `L_SAVE`, `L_RESTORE`, and `L_END_PGM`.
- Save-state layout is computed as VGPR block, SGPR block, then HWREG block. `get_vgpr_size_bytes`, `get_sgpr_size_bytes`, and `get_hwreg_size_bytes` define the offsets used by both save and restore.
- Buffer resource words `s_save_buf_rsrc0..3` and `s_restore_buf_rsrc0..3` describe the global memory save area. `S_SAVE_BUF_RSRC_WORD1_STRIDE` sets a 4-byte stride and `S_SAVE_BUF_RSRC_WORD3_MISC` selects 32-bit buffer format and add-tid addressing.
- Trap state and status fields include `SQ_WAVE_TRAPSTS_SAVECTX_MASK`, `SQ_WAVE_TRAPSTS_EXCE_MASK`, `SQ_WAVE_STATUS_SPI_PRIO_MASK`, `SQ_WAVE_STATUS_INST_ATC_MASK`, and XNACK/IB replay fields saved through `S_SAVE_PC_HI_RCNT_MASK` and `S_SAVE_PC_HI_FIRST_REPLAY_MASK`.
- Helper functions at the bottom abstract memory access and register packing: `write_hwreg_to_mem`, `write_16sgpr_to_mem`, `read_hwreg_from_mem`, `read_16sgpr_from_mem`, and `set_status_without_spi_prio`.

## Control Flow

The first instruction branches to `L_SKIP_RESTORE`; the alternate `L_JUMP_TO_RESTORE` path branches to `L_RESTORE`. On normal trap entry, the handler saves `STATUS`, clears SPI priority bits, reads `TRAPSTS`, and branches to `L_SAVE` if `SAVECTX` is set.

For non-CWSR traps, the handler loads second-level TBA/TMA from `[tma_lo,tma_hi]`. If a second-level trap handler is configured, it restores status without the SPI priority field and jumps with `s_setpc_b64`. If none is configured, it checks whether the event was an exception; trap instructions advance PC by 4 before returning with `s_rfe_b64`, while exceptions return to the current PC.

`L_SAVE` clears the save-context bit, saves `XNACK_MASK`, folds IB replay state into the high PC word, sends `MSG_SAVEWAVE`, then waits for SPI to write `EXEC`. It builds the save buffer resource, preserves `m0`, writes HW registers, SGPRs, LDS contents, and VGPRs to the save area. LDS save uses `s_barrier`, per-lane LDS reads, and buffer stores. VGPR save loops in four-VGPR groups using buffer stores with lane-derived offsets.

`L_RESTORE` rebuilds the same resource, restores LDS first, restores VGPRs, restores SGPRs, then reads HW registers. It restores `m0`, `EXEC`, `TRAPSTS` in pre/post-SAVECTX pieces, `MODE`, IB replay state, and `STATUS` without SPI priority. A final `s_barrier` protects LDS visibility before `s_rfe_restore_b64` returns to the wave.

## Dependencies

- AMD GCN VI shader assembly syntax, including scalar/vector register names, `hwreg(...)`, `s_setreg_b32`, `s_rfe_restore_b64`, `buffer_store_dword`, `buffer_load_dword`, and LDS `ds_*` operations.
- SPI trap protocol: `MSG_SAVEWAVE` provides the save buffer address in `EXEC`, and the trap temporaries contain PC/TBA/TMA state on entry.
- The memory layout is shared with the KFD CWSR runtime and must match the restore path exactly.
- The second-level trap path depends on TBA/TMA memory being populated by the debugger/runtime.

## Integration Points

- Kernel-side KFD scheduling uses this handler blob when preempting/restoring gfx8 compute waves.
- Debugger or runtime trap handlers integrate through the second-level TBA/TMA pointer loaded from TMA.
- Save/restore memory is the SPI-provided backing area addressed by `s_save_spi_init_lo/hi` and `s_restore_spi_init_lo/hi`.
- XNACK and instruction ATC state integrate with wave resume through `XNACK_MASK`, `IB_STS`, and `s_rfe_restore_b64`.

## Risks

- Register aliasing is tight: `s_save_tmp` aliases `s_save_buf_rsrc2`, and several restore temporaries reuse trap registers. Reordering memory operations around these aliases can corrupt the resource descriptor or restored state.
- Save and restore offset calculations must stay symmetric. Any change to VGPR/SGPR/HWREG sizes must update both paths and helper functions.
- The handler manually avoids writing `TRAPSTS.SAVECTX` during restore because an external save may arrive concurrently. Full-register writes would risk losing that event.
- LDS save/restore depends on barriers and wave participation. Removing or moving barriers can expose partially restored LDS to peer waves.
- PC high bits carry non-PC metadata such as replay counters and first-replay state; masking at the wrong time can lose replay state or corrupt return PC.

## Test/Build Signals

- The file header gives the direct assembly smoke test: `PROJECT=vi ./sp3 cwsr_trap_handler_gfx8.asm -hex tmp.hex`.
- Useful validation signals are successful preprocessing/assembly, no unresolved helper macros/functions, and a generated hex blob with stable instruction encoding.
- Runtime validation requires CWSR preemption/resume on gfx8 hardware, with coverage for normal save/restore, non-CWSR trap return, second-level trap delegation, XNACK replay state, and LDS preservation.
