# Research: sources/linux/arch/powerpc/kernel/vector.S

## Purpose
This file contains low-level assembly helpers for saving/restoring VMX state and for emulating selected vector floating-point operations used by the software Altivec emulation path.

## Important APIs/Data Structures
- Exported state-management symbols include `load_vr_state`, `store_vr_state`, `load_up_altivec`, `save_altivec`, and `load_up_vsx`.
- FP helper routines `fpenable`/`fpdisable` temporarily enable floating-point execution in the kernel.
- Exported emulation primitives include `vaddfp`, `vsubfp`, `vmaddfp`, `vnmsubfp`, `vrefp`, and `vrsqrtefp`.
- Uses thread and PACA layout offsets such as `THREAD_VRSTATE`, `THREAD_LOAD_VEC`, and `PACACURRENT`.

## Control Flow
The state-management routines enable VMX/VSX in MSR as needed, load or save register files to the task’s thread state, and adjust lazy-usage flags. The math helpers switch on FP temporarily, execute per-lane scalar FP instructions in loops over vector elements, and then restore the previous FP environment before returning.

## Dependencies
- Architecture register/state macros, thread offsets, PACA layout, and assembly save/restore helpers.
- Used together with C-side Altivec emulation logic in `vecemu.c`.

## Integration Points
- Called by context-switch / unavailable-exception paths to manage VMX and VSX ownership.
- Provides the concrete arithmetic helpers invoked by `vecemu.c`.

## Risks
- MSR manipulation, PACA updates, and lazy state management are architecture-critical; mistakes can corrupt task context or crash in interrupt paths.
- The assembly comments note platform/ABI sensitivities, especially on 32-bit and Book3S64 paths.

## Test/Build Signals
- Several symbols are exported and/or marked no-kprobe, indicating they are used in sensitive low-level paths.
- Validation is largely runtime: correct vector context switching and matching emulation results for trapped VMX instructions.
