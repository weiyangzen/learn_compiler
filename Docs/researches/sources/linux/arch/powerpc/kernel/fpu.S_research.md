# Research: sources/linux/arch/powerpc/kernel/fpu.S

## Purpose
This file provides shared low-level floating-point save/restore routines for powerpc kernels. It supports both plain FPR and VSX-backed register state, exports generic state load/store helpers, and implements the common "enable and load current task FPU state" and "save task FPU state" entry points used by exception and context-switch logic.

## Important APIs/Data Structures
- `load_fp_state` restores a complete floating-point state block, including FPSCR.
- `store_fp_state` stores a complete floating-point state block and preserves the caller’s live `fr0`/VSR0 content by restoring it afterward.
- `load_up_fpu` enables FP (and optionally VSX) in MSR, marks the current thread as owning loaded FP state, and restores that thread’s saved registers.
- `save_fpu` writes the current task’s live FP/VSX state into either `THREAD_FPSAVEAREA` or the in-thread `THREAD_FPSTATE`.
- Macro families `REST_32FPVSRS`, `SAVE_32FPVSRS`, and `REST_1FPVSR` abstract the FPR-versus-VSR distinction under `CONFIG_VSX`.
- The main data structures are the per-thread save areas referenced by offsets such as `THREAD_FPSTATE`, `THREAD_FPSAVEAREA`, `THREAD_FPEXC_MODE`, and `FPSTATE_FPSCR`.

## Control Flow
- `load_fp_state` assumes FP is already enabled, loads the saved FPSCR first, restores it with `MTFSF_L`, then restores all register state and returns.
- `store_fp_state` saves all register state, snapshots FPSCR with `mffs`, stores it, restores the scratch register it used, and returns.
- `load_up_fpu` is the lazy-FPU activation path:
  - read and modify MSR to enable FP and optionally VSX,
  - update the interrupted-frame MSR bits that should be in effect on return,
  - mark `THREAD_LOAD_FP` as set,
  - load the current thread’s FPSCR and FP/VSX registers,
  - return directly to the surrounding exception logic.
- `save_fpu` locates the destination save area, writes all FP/VSX registers and FPSCR, restores its scratch register, and returns with FP still usable in kernel context.

## Dependencies
- Depends on register/offset headers such as `asm/reg.h`, `asm/thread_info.h`, `asm/asm-offsets.h`, and `asm/ptrace.h`.
- Uses feature-fixup support from `asm/feature-fixups.h` to switch between VSX and non-VSX implementations at runtime.
- Integrates with PACA/current-task conventions on 64-bit builds and thread-info conventions on 32-bit builds.

## Integration Points
- Exported symbols `load_fp_state` and `store_fp_state` are available to the wider kernel and are explicitly marked as non-kprobe targets.
- `load_up_fpu` is intended to be reached from FP-unavailable exception handling and lazy context restore paths.
- `save_fpu` participates in task state preservation across preemption, exception exit, or explicit context-switch save logic.

## Risks
- The routines rely on precise MSR state assumptions; calling them without FP enabled where required would fail catastrophically.
- The code must preserve scratch registers exactly because it runs in exception-sensitive contexts and on 32-bit it is limited to the registers that fast exception return will restore.
- VSX feature patching changes the register save shape at runtime, so mismatches between compiled offsets and active CPU capability would corrupt task state.

## Test/Build Signals
- Build-time signals come from `CONFIG_VSX`, `CONFIG_PPC32`, and `CONFIG_PPC_BOOK3S_64` conditionals assembling the right variants.
- Runtime validation would involve successful lazy FPU enable, correct floating-point state retention across task switches, and correct FPSCR preservation.
- The `EXPORT_SYMBOL` usage indicates these entry points are part of stable intra-architecture contracts; link failures or offset mismatches would surface early in bring-up.

