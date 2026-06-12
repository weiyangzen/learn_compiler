# Research: sources/linux/arch/x86/kernel/rethook.c

## Purpose
- Implements the x86 architecture backend for generic `rethook`, using a trampoline that intercepts function returns and routes them through the rethook handler with a synthesized `pt_regs` frame.

## Important APIs/Data Structures
- Assembly trampoline `arch_rethook_trampoline`.
- `arch_rethook_trampoline_callback()`: converts the trampoline stack layout into a callback into `rethook_trampoline_handler()`.
- `arch_rethook_fixup_return()`: restores the original return address after the hook handler runs.
- `arch_rethook_prepare()`: replaces the target stack return address with the trampoline and records original metadata in `struct rethook_node`.

## Control Flow
- `arch_rethook_prepare()` snapshots the current return address/frame and patches the return slot to point at `arch_rethook_trampoline`.
- When the instrumented function returns, the trampoline saves state, fakes enough frame metadata for unwinding, and calls `arch_rethook_trampoline_callback()`.
- The callback fixes fields in `pt_regs`, invokes the generic rethook trampoline handler with a frame-pointer reference, and copies flags into the `ss` slot so the trampoline can restore them and immediately `RET`.
- `arch_rethook_fixup_return()` replaces the fake return address with the real one once the generic handler has decided where control should resume.

## Dependencies
- Depends on generic rethook infrastructure, kprobes/common save-restore string macros, objtool unwind annotations, and x86 `pt_regs` conventions.

## Integration Points
- Used by any subsystem relying on generic `rethook` on x86, often in tracing/probing instrumentation flows.
- Explicitly marked non-probeable/nonstandard-frame to keep unwinding and instrumentation sane.

## Risks
- Stack layout and unwind metadata must match exactly; otherwise return interception corrupts control flow or breaks unwinding.
- The trampoline lives in a probe-sensitive area and intentionally manipulates fake frame state, making maintenance error-prone.

## Test/Build Signals
- `NOKPROBE_SYMBOL` and `STACK_FRAME_NON_STANDARD_FP` annotations signal the special handling required.
- Runtime validation is through correct return-hook firing and stable unwinding in tracing/probing scenarios.

