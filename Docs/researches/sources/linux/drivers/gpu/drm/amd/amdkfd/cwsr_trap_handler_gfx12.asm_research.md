# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx12.asm

## Purpose

This file is the gfx12-generation KFD CWSR trap handler. It saves and restores compute wave state using gfx12 privileged wave registers, supports GC 12.0.3-specific features such as 57-bit addressing, XNACK state, banked VGPR metadata, named barriers, cluster barriers, and instruction fixup, and retains the common second-level trap forwarding model used by earlier handlers.

## Important APIs/Data Structures

- ASIC feature gates: `CHIP_GFX12`, `CHIP_GC_12_0_3`, `HAVE_XNACK`, `HAVE_57BIT_ADDRESS`, `HAVE_BANKED_VGPRS`, `NUM_NAMED_BARRIERS`, `HAVE_CLUSTER_BARRIER`, `RELAXED_SCHEDULING_IN_TRAP`, `HAVE_INSTRUCTION_FIXUP`, `WAVE32_ONLY`, and `SAVE_TTMPS_IN_SGPR_BLOCK`.
- The handler uses gfx12 register names such as `HW_REG_WAVE_STATE_PRIV`, `HW_REG_WAVE_EXCP_FLAG_PRIV`, `HW_REG_WAVE_SCHED_MODE`, `HW_REG_WAVE_XNACK_STATE_PRIV`, `HW_REG_WAVE_TRAP_CTRL`, and `HW_REG_WAVE_STATUS`.
- Save layout is VGPR, SGPR, HWREG, optional named barrier state, optional cluster barrier state, TTMP placement, LDS, and VGPR data. `get_vgpr_size_bytes`, `get_sgpr_size_bytes`, `get_hwreg_size_bytes`, and `get_wave_size2` calculate sizes.
- Barrier-specific state is encoded by `BARRIER_STATE_*`, `NAMED_BARRIERS_SR_OFFSET_FROM_HWREG`, and `SQ_WAVE_STATE_PRIV_ALL_BARRIER_COMPLETE_MASK`.
- Helper functions include `write_hwreg_to_v2`, `write_16sgpr_to_v2`, `write_12sgpr_to_v2`, `save_and_clear_xnack_state_priv`, `restore_xnack_state_priv`, `wait_trap_barriers`, `restore_barrier_signal_count`, `restore_sched_mode`, and `fixup_instruction`.

## Control Flow

Entry branches to normal trap handling, with an alternate branch to `L_RESTORE`. For plain gfx12, relaxed scheduling mode is saved from `HW_REG_WAVE_SCHED_MODE`, normal dependency mode is restored during trap execution, and the original mode is packed into `ttmp11`.

The trap path reads `WAVE_STATE_PRIV` and `WAVE_EXCP_FLAG_PRIV`. Halted waves check host trap then `SAVE_CONTEXT`; non-halted waves check non-maskable exception flags, enabled address-watch/trap-after-instruction bits, trap ID, and the single-step workaround before saving. The second-level trap path obtains TMA with `MSG_RTN_GET_TMA`, loads the debug flag and second-level TBA/TMA, optionally restores scheduling mode, and jumps if configured. Without a second-level handler it advances trap PC or halts/rewinds non-trap exceptions, optionally performs instruction fixup, restores XNACK and scheduling state, then returns.

`L_SAVE` handles no-VGPR termination, clears save-context, saves XNACK state and optional instruction fixup metadata, sends `MSG_RTN_SAVE_WAVE`, builds 57-bit-aware base/current addresses, and writes TTMPs. `L_SAVE_HWREG` records PC, exec, state/excp flags, XNACK, mode, scratch, trap control, wave status, group barrier state, cluster barrier state, and scheduling mode. It waits for trap barriers before finalizing barrier-complete bits. SGPRs are packed through `v2` lanes, then LDS and VGPRs are saved with global add-tid operations.

`L_RESTORE` restores LDS, VGPRs, SGPRs, and HWREG state. The restore HWREG path reloads privileged state, restores named barrier signal counts, reconstructs group and cluster barrier state, restores XNACK and scheduling mode, reloads TTMPs, waits for trap barriers, and returns with `s_rfe_b64`. Cluster barrier paths use negative barrier IDs for trap-internal synchronization.

`fixup_instruction` loads instruction words at and after the return PC and adjusts the PC for instruction encodings that need replay alignment on GC 12.0.3. It handles one-, two-, and three-dword forms including VOP families and VOPD/VOP3P cases.

## Dependencies

- gfx12 shader assembly with return-message, global add-tid load/store, barrier, and privileged wave-register instructions.
- C preprocessing with the correct `ASIC_FAMILY`; several code paths are compile-time exclusive and one guard rejects XNACK without wave32-only support.
- SPI save-wave protocol through `MSG_RTN_SAVE_WAVE` and TMA discovery through `MSG_RTN_GET_TMA`.
- Gfx12 barrier hardware state APIs: `s_get_barrier_state`, `s_barrier_init`, `s_barrier_signal`, `s_barrier_signal_isfirst`, `s_barrier_wait`, and `MSG_RTN_GET_CLUSTER_BARRIER_STATE`.
- Shared save area contract with KFD for HWREG, SGPR, VGPR, barrier, TTMP, and LDS blocks.

## Integration Points

- KFD CWSR scheduling uses this handler for gfx12 and GC 12.0.3 wave preemption/resume.
- Debugger traps integrate through second-level TBA/TMA, host-trap flags, debug enabled storage in `ttmp11`, and instruction-fixup logic.
- Runtime barrier semantics integrate through saved group, named, and cluster barrier state so restored waves can rejoin pending synchronization correctly.
- XNACK replay integrates through `WAVE_XNACK_STATE_PRIV` rather than the older `IB_STS` save/restore model.
- Banked VGPR support integrates by preserving `DST_SRC0_SRC1_VGPR_MSB` bits in `MODE` via metadata stored in the high PC word.

## Risks

- Barrier state is more complex than older handlers. Saving too early, restoring signal counts incorrectly, or removing trap-internal waits can strand waves at group or cluster barriers.
- GC 12.0.3-only features interact: wave32-only, XNACK, banked VGPRs, 57-bit addresses, named barriers, and instruction fixup must be tested as a set.
- Address width handling uses `ADDRESS_HI32_MASK`; using older 48-bit assumptions on 57-bit targets would truncate save-memory addresses.
- Relaxed scheduling mode is temporarily changed in traps. Missing a restore on any exit path can alter wave scheduling after return.
- `fixup_instruction` encodes detailed instruction-size knowledge. Adding new instruction encodings or changing masks without broad testing can return to the wrong PC.

## Test/Build Signals

- The header documents the gfx12 build command: `cpp -DASIC_FAMILY=CHIP_GFX12 ...` followed by `sp3 ... -hex`; GC 12.0.3 should also be built by defining `CHIP_GC_12_0_3` to exercise the feature-heavy path.
- Compile validation should cover both `CHIP_GFX12` and `CHIP_GC_12_0_3` because scheduling, XNACK, barrier, 57-bit, TTMP, and fixup code changes with the macro.
- Runtime validation should include save/restore across group barriers, named barriers, cluster barriers, XNACK replay, banked VGPR workloads, 57-bit save addresses, second-level traps, and instruction fixup return cases.
