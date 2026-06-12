# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx10.asm

## Purpose

This file is the CWSR trap handler for gfx10 and gfx11-era AMD KFD targets, including Navi1x, Sienna Cichlid, and Plum Bonito. It handles compute wave context save/restore, forwards non-CWSR traps to a second-level handler, and includes target-specific paths for XNACK, wave32/wave64, gfx11 software save-after-trap behavior, missing single-step exceptions, and store-path restrictions.

## Important APIs/Data Structures

- ASIC selectors and features: `CHIP_NAVI10`, `CHIP_SIENNA_CICHLID`, `CHIP_PLUM_BONITO`, `NO_SQC_STORE`, `HAVE_XNACK`, `HAVE_SENDMSG_RTN`, `HAVE_BUFFER_LDS_LOAD`, `SW_SA_TRAP`, and `SAVE_AFTER_XNACK_ERROR`.
- Major labels: `L_SKIP_RESTORE`, `L_FETCH_2ND_TRAP`, `L_SAVE`, `L_SAVE_HWREG`, `L_SAVE_LDS`, `L_SAVE_VGPR`, `L_SAVE_SHARED_VGPR`, `L_RESTORE`, `L_RESTORE_LDS`, `L_RESTORE_VGPR`, `L_RESTORE_SHARED_VGPR`, `L_RESTORE_SGPR`, and `L_RESTORE_HWREG`.
- Status and trap fields include `S_STATUS_HWREG`, `S_STATUS_ALWAYS_CLEAR_MASK`, `S_STATUS_HALT_MASK`, `S_TRAPSTS_NON_MASKABLE_EXCP_MASK`, `S_TRAPSTS_RESTORE_PART_*`, `S_SAVE_PC_HI_TRAP_ID_MASK`, and `S_SAVE_PC_HI_HT_MASK`.
- Save area layout includes VGPR, shared VGPR, SGPR, HWREG, TTMP, and LDS regions. Size helpers include `get_vgpr_size_bytes`, `get_svgpr_size_bytes`, `get_sgpr_size_bytes`, `get_hwreg_size_bytes`, and `get_wave_size2`.
- Helper routines abstract packing and memory movement: `write_hwreg_to_mem`, `write_16sgpr_to_mem`, `read_hwreg_from_mem`, `read_16sgpr_from_mem`, `write_vgpr_to_mem_with_sqc`, `check_if_tcp_store_ok`, `save_and_clear_ib_sts`, and `restore_ib_sts`.

## Control Flow

The shader starts by branching to the non-restore entry; `L_JUMP_TO_RESTORE` is the alternate restore entry. On trap entry, it saves `STATUS`, clears priority/ECC bits, reads `TRAPSTS`, and for `SW_SA_TRAP` may issue `s_barrier` or spin until `SAVECTX` is visible.

Halted waves are checked for host traps and save-context events. Non-halted waves first give non-maskable exceptions, enabled maskable exceptions, trap IDs, and the single-step workaround a chance to route to the second-level trap path. Only after these checks does a save-context event enter `L_SAVE`.

`L_FETCH_2ND_TRAP` saves IB state when XNACK exists, obtains TMA either through `MSG_RTN_GET_TMA` or shader TMA registers, loads the debug flag and second-level TBA/TMA, and jumps to the second-level handler when present. Without a second-level handler, trap instructions advance PC, non-trap exceptions may set HALT and rewind away from `S_ENDPGM`, and the handler restores status before `s_rfe_b64`.

`L_SAVE` clears `SAVECTX`, handles no-VGPR termination on Plum Bonito, exchanges with SPI using `MSG_SAVEWAVE` or `MSG_RTN_SAVE_WAVE`, saves TTMPs, then serializes HW registers, SGPRs, LDS, VGPRs, and shared VGPRs. Wave32 and wave64 paths use different per-lane strides. Newer `NO_SQC_STORE` targets save through global add-tid stores; older targets can use SQC store helpers unless XNACK/error checks require TCP stores.

`L_RESTORE` reconstructs the resource, restores LDS, VGPRs, shared VGPRs, SGPRs, HW registers, TTMPs, XNACK/IB state, status/trap state, and returns using either privileged `s_setpc_b64`/`s_rfe_b64` behavior depending on target state. It includes barriers to make restored LDS visible before the wave resumes.

## Dependencies

- AMD gfx10/gfx11 shader assembly and the `sp3` assembler after C preprocessing with `ASIC_FAMILY`.
- Hardware registers for `STATUS`, `TRAPSTS`, `MODE`, `IB_STS`, `GPR_ALLOC`, `LDS_ALLOC`, flat scratch, and TMA.
- SPI trap protocol, especially save-wave messages and return-message forms available on Plum Bonito.
- Memory operations use either scalar stores, buffer stores/loads, or global add-tid stores depending on ASIC feature flags.
- The trap handler relies on debug dispatch initialization of TTMP fields and the save area layout expected by the KFD runtime.

## Integration Points

- KFD uses the generated hex blobs for CWSR preemption on Navi/gfx10 and gfx11-family devices.
- Debugger integration uses second-level TBA/TMA, trap ID, host-trap, debug-enabled flag, and single-step workaround routing.
- XNACK replay state integrates through `IB_STS`, replay metadata stored in TTMP/PC fields, and optional save-after-XNACK store workarounds.
- Shared VGPR support is reflected in `SQ_WAVE_LDS_ALLOC_VGPR_SHARED_SIZE_*` and the dedicated save/restore shared-VGPR loops.

## Risks

- The save path has multiple architecture-specific memory paths. Mistakes in `NO_SQC_STORE`, `HAVE_BUFFER_LDS_LOAD`, or XNACK workaround guards can silently corrupt saved state.
- Wave32 and wave64 use different lane counts, offsets, and `EXEC` masks. Cross-wiring these paths corrupts VGPR/LDS layout.
- The second-level trap path uses limited TTMP registers because many hold SPI/debug data. Adding temporaries can overwrite state needed later.
- The Plum Bonito software save-after-trap path relies on PC high flag bits and barriers; altering the ordering can deadlock dependent waves or miss early traps.
- Restoring `TRAPSTS` is split across writable ranges to avoid losing concurrent `SAVECTX`; full restoration would be unsafe.

## Test/Build Signals

- The header documents build commands for `CHIP_NAVI10`, `CHIP_SIENNA_CICHLID`, and `CHIP_PLUM_BONITO` using `cpp` followed by `sp3 -hex`.
- Build validation should cover all three feature combinations because important code is gated by XNACK, return-message, SQC-store, and buffer-LDS-load macros.
- Runtime signals should include successful CWSR preemption/resume for wave32 and wave64 kernels, debugger second-level traps, XNACK replay/error scenarios, LDS preservation, and shared-VGPR workloads where supported.
