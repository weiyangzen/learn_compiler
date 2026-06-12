# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-altivec.c

## Purpose
`ptrace-altivec.c` exposes the VMX/Altivec register file as a ptrace regset, including vector registers, VSCR, and `vrsave`.

## Important APIs/Data Structures
- `vr_active()`: reports whether the VMX regset should be visible by checking `thread.used_vr`.
- `vr_get()` / `vr_set()`: transfer a 34-quadword user buffer layout.
- Uses `struct thread_vr_state` and `thread.vrsave`.

## Control Flow
- Each entry first calls `flush_altivec_to_thread(target)` so live CPU state is materialized into `thread`.
- `vr_get()` writes the contiguous `vr_state` block, then emits a zero-padded temporary where only the low word contains `vrsave`.
- `vr_set()` copies the first 33 vector slots into `vr_state`, then separately copies the final `vrsave` word back into `thread.vrsave`.

## Dependencies
- Built only when `CONFIG_ALTIVEC` is enabled.
- Depends on `user_regset_copyin()`, `membuf_write()`, and Altivec thread-state layout assumptions.
- `BUILD_BUG_ON` checks require `vscr` to be adjacent to `vr[32]`.

## Integration Points
- Registered from `ptrace-view.c` as `REGSET_VMX`.
- Used by `ptrace.c` for `PTRACE_GETVRREGS` and `PTRACE_SETVRREGS`.
- Shares state expectations with signal handling and other VMX save/restore code, as noted in the file comments.

## Risks
- The ABI packs `vrsave` into only the low word of the last vector-sized object; mismatches here would corrupt user-visible layout.
- Visibility depends on `used_vr`; stale usage tracking could hide valid state or expose meaningless zeroes.

## Test/Build Signals
- `BUILD_BUG_ON` catches layout drift in `struct thread_vr_state`.
- Feature gating in the Makefile and `vr_active()` is the main build/runtime signal that the regset only exists on Altivec-capable builds/tasks.
