# Research: sources/linux/arch/powerpc/perf/callchain_32.c

## Purpose
Implements user-space perf callchain unwinding for 32-bit PowerPC tasks, including recognition and recovery across both legacy and RT signal frames.

## Important APIs/data structures
- `read_user_stack_32()`: 32-bit typed wrapper around `__read_user_stack()`.
- `struct signal_frame_32` and `struct rt_signal_frame_32`: local descriptions of non-RT and RT signal stack layouts.
- Signal-frame helpers: `is_sigreturn_32_address()`, `is_rt_sigreturn_32_address()`, `sane_signal_32_frame()`, `sane_rt_signal_32_frame()`, and `signal_frame_32_regs()`.
- `perf_callchain_user_32()`: the actual 32-bit user unwinder.

## Control flow
- Unwinding starts from `regs->gpr[1]` and current NIP/LR.
- Each loop reads the next stack pointer and, after the first frame, the next saved IP from the user frame.
- The walker checks whether the current frame is a non-RT or RT signal frame, using both trampoline-address recognition and sanity checks on embedded register pointers.
- If a signal frame is recognized, unwinding restarts from the saved machine context in that frame and inserts a `PERF_CONTEXT_USER` marker.
- Otherwise it uses LR for the first frame, then saved frame values for subsequent frames, storing IPs until stack depth or validation limits are hit.

## Dependencies
- Depends on VDSO symbol lookup (`sigtramp32`, `sigtramp_rt32`), 32-bit signal/ucontext layouts, and register index constants like `PT_NIP`, `PT_LNK`, and `PT_R1`.
- Uses `invalid_user_sp()` and `__read_user_stack()` from `callchain.h`.

## Integration points
- Called by `perf_callchain_user()` in `callchain.c` for 32-bit tasks, including compat tasks on PPC64 when `CONFIG_PPC64` is enabled.
- Must stay aligned with kernel signal-frame construction and VDSO trampoline definitions.

## Risks
- Signal-frame detection is heuristic but ABI-aware; if layout, offsets, or trampoline placement change, user callchains can break or skip frames.
- Reads happen in sampling context, so all validation must remain fault-avoiding.
- Alternate signal stacks can legitimately move stack pointers “backward”, so the code carefully permits that pattern; tightening this would regress real workloads.

## Test/build signals
- The file is built directly on PPC32 and additionally as compat support when `CONFIG_COMPAT` is enabled.
- Presence of VDSO and signal-frame logic indicates runtime validation primarily comes from perf callchain behavior across signals and compat execution.
