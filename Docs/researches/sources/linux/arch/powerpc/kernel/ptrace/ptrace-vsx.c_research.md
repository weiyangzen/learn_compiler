# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-vsx.c

## Purpose
`ptrace-vsx.c` implements the FPR and VSX regset backends for VSX-enabled kernels. It preserves the traditional FPR ABI while also exposing the lower halves of the VSX register extensions.

## Important APIs/Data Structures
- FPR regset: `fpr_get()` / `fpr_set()`.
- VSX regset: `vsr_active()`, `vsr_get()`, `vsr_set()`.
- Uses `thread.fp_state`, `TS_FPR(i)`, `TS_VSRLOWOFFSET`, and `thread.used_vsr`.

## Control Flow
- `fpr_get()` and `fpr_set()` first flush FP state, then stage data through a local `u64 buf[33]` because the VSX-enabled thread layout is not copied out directly.
- `vsr_active()` flushes VSX state and exposes the regset only if `used_vsr` is set.
- `vsr_get()` flushes TM, FP, Altivec, and VSX state, then copies the low 64-bit VSX lanes from each FPR slot into a 32-entry buffer.
- `vsr_set()` uses the same flush path, copies in the user buffer, and writes the low VSX lanes back into `thread.fp_state.fpr[][TS_VSRLOWOFFSET]`.

## Dependencies
- Built only when `CONFIG_VSX` is enabled.
- Depends on `flush_tmregs_to_thread()`, `flush_fp_to_thread()`, `flush_altivec_to_thread()`, and `flush_vsx_to_thread()`.

## Integration Points
- `ptrace-view.c` uses `fpr_get/set` for `REGSET_FPR` and `vsr_*` for `REGSET_VSX`.
- `ptrace.c` exposes the VSX regset through `PTRACE_GETVSRREGS` / `PTRACE_SETVSRREGS`.
- The file comment notes that complete VSX state requires combining this regset with the FP and VMX regsets.

## Risks
- The ABI intentionally splits complete VSX state across multiple regsets; debuggers must know that this file only handles the lower 32 128-bit VSX registers’ low halves.
- The extra flushes are necessary because TM/FP/VMX/VSX state overlaps; missing one would return stale data.

## Test/Build Signals
- The Makefile selects this file instead of `ptrace-novsx.c`, making the one-backend rule a primary build signal.
- Successful transfer of local staging buffers is essential because no direct structure copy is used here.
