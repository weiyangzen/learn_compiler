# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-tm.c

## Purpose
`ptrace-tm.c` exposes PowerPC transactional-memory checkpointed and TM-specific state through ptrace regsets. It lets debuggers inspect or modify checkpointed GPR/FPR/VMX/VSX state plus TM SPRs and selected checkpointed special registers.

## Important APIs/Data Structures
- `flush_tmregs_to_thread()`: synchronizes live TM state into `thread` when the target is current.
- Checkpointed GPR path: `tm_cgpr_active/get/set()`, plus 32-bit variants `tm_cgpr32_get/set()`.
- Checkpointed FP/vector paths: `tm_cfpr_*`, `tm_cvmx_*`, `tm_cvsx_*`.
- TM SPR paths: `tm_spr_*`, `tm_tar_*`, `tm_ppr_*`, `tm_dscr_*`.
- Uses `thread.ckpt_regs`, `ckfp_state`, `ckvr_state`, `ckvrsave`, `tm_tfhar`, `tm_texasr`, `tm_tfiar`, `tm_tar`, `tm_ppr`, and `tm_dscr`.

## Control Flow
- `flush_tmregs_to_thread()` does nothing unless the CPU supports TM and the target is `current`; suspended transactions are reclaimed, otherwise live SPRs are saved.
- Most `*_active()` helpers first reject systems without `CPU_FTR_TM`, then expose regsets only if `MSR_TM_ACTIVE(target->thread.regs->msr)` is true.
- Get/set handlers flush TM, FP, Altivec, and sometimes VSX state before touching checkpointed fields.
- GPR regsets mirror the generic `gpr_set` logic, including special handling for writable MSR bits and trap encoding.
- Floating/vector regsets stage data in local buffers when the thread layout is not directly ABI-compatible.
- TM SPR getters/setters operate on a contiguous triple of `tm_tfhar`, `tm_texasr`, and `tm_tfiar`.

## Dependencies
- Requires `CONFIG_PPC_TRANSACTIONAL_MEM`, `CPU_FTR_TM`, and TM helpers from `<asm/tm.h>` / `<asm/asm-prototypes.h>`.
- Reuses shared ptrace helpers such as `gpr32_get_common()`, `gpr32_set_common()`, `MSR_DEBUGCHANGE`, and `set_trap()`.
- Depends on other register save helpers: `flush_fp_to_thread()`, `flush_altivec_to_thread()`, and `flush_vsx_to_thread()`.

## Integration Points
- `ptrace-view.c` adds these handlers to both native and compat regset arrays under `REGSET_TM_*`.
- The regsets give debuggers direct access to checkpointed state that differs from the task’s current running register file.

## Risks
- TM state exists in multiple forms at once: live transactional state, checkpointed state, and current thread state. Missing a flush causes stale or inconsistent debugger views.
- Many handlers expose data only when a transaction is active; callers must distinguish `0`, `-ENODATA`, and `-ENODEV`.
- Layout assumptions across `thread_struct` and nested save areas are enforced with `BUILD_BUG_ON`; any drift is ABI-critical.

## Test/Build Signals
- Numerous `BUILD_BUG_ON` checks validate structure adjacency for TM SPRs and vector/FP layouts.
- The code is heavily feature-gated; successful compilation on TM-enabled and TM-disabled builds is an important signal.
- Runtime correctness depends on observing expected regset visibility and checkpointed values only while `MSR_TM_ACTIVE` is set.
