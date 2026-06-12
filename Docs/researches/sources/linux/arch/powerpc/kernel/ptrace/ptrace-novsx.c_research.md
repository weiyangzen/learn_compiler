# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-novsx.c

## Purpose
`ptrace-novsx.c` provides the floating-point regset implementation used when VSX support is not enabled. It exposes `fp_state` as a simple contiguous 33-element payload.

## Important APIs/Data Structures
- `fpr_get()`: writes 32 FPRs plus FPSCR to a `membuf`.
- `fpr_set()`: copies user data back into `thread.fp_state`.
- Uses `struct thread_fp_state`.

## Control Flow
- With FPU register support enabled, both functions flush live FP state first.
- `fpr_get()` writes the `thread.fp_state` block directly after asserting that `fpscr` follows `fpr[32]`.
- `fpr_set()` copies the full incoming buffer into `thread.fp_state`.
- Without FPU registers, `fpr_get()` returns zero-filled output and `fpr_set()` becomes a no-op success.

## Dependencies
- Selected by the Makefile when `CONFIG_VSX` is not set.
- Depends on `CONFIG_PPC_FPU_REGS`, `flush_fp_to_thread()`, and regset helper primitives.

## Integration Points
- `ptrace-view.c` binds these functions to `REGSET_FPR` when the non-VSX backend is compiled.
- The ABI layout matches the comments shared with VSX-enabled code but omits the extra copying needed there.

## Risks
- Layout assumptions are baked into `BUILD_BUG_ON`; structure drift would corrupt the user ABI.
- Returning success on FPU-absent builds means user space sees a degenerate zero-valued regset rather than an explicit failure.

## Test/Build Signals
- `BUILD_BUG_ON` enforces contiguity between `fpr[32]` and `fpscr`.
- The Makefile’s mutual exclusion with `ptrace-vsx.o` is a major correctness signal.
