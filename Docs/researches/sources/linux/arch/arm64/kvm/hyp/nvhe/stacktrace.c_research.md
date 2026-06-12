# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/stacktrace.c

## Purpose
This file prepares nVHE backtrace data for panic diagnostics. In non-protected mode it records enough metadata for the host to unwind the hyp stack from EL1, while in protected mode it can proactively unwind and store a bounded backtrace into a shared buffer.

## Important APIs/data structures
- Per-CPU `overflow_stack` provides the dedicated overflow stack used by panic paths.
- Per-CPU `kvm_stacktrace_info` stores the non-protected unwind metadata exported to the host.
- Optional per-CPU `pkvm_stacktrace` stores the protected-mode backtrace when `CONFIG_PKVM_STACKTRACE` is enabled.
- `kvm_nvhe_prepare_backtrace()` is the public entry point, selecting protected vs non-protected behavior.
- `hyp_prepare_backtrace()` records stack base, overflow stack base, frame pointer, and PC.
- `pkvm_save_backtrace()` initializes an unwind state over the overflow and hyp stacks and serializes PCs into the shared buffer.

## Control flow
- On panic, `switch.c::hyp_panic()` calls `kvm_nvhe_prepare_backtrace()` with the current frame pointer and program counter.
- In non-protected mode the function only records metadata; the actual unwind is deferred to host-side tooling.
- In protected mode and when enabled by config, the file performs the unwind locally using `kvm_nvhe_unwind_init()` plus repeated `unwind_next_frame_record()` calls until the consumer buffer is full or unwinding stops.

## Dependencies
- Uses percpu machinery, init parameters, and optional unwind support from `asm/stacktrace/nvhe.h`.
- Assumes the guarded stack layout produced by `mm.c::pkvm_create_stack()` and the overflow stack symbol used by `host.S`.

## Integration points
- Panic assembly/C paths rely on this file for postmortem state export.
- The host-side panic handler must understand the `kvm_nvhe_stacktrace_info` contract for non-protected unwinding.

## Risks
- Protected-mode backtraces are bounded and may truncate silently once only the delimiter slot remains.
- If stack bounds are wrong or the frame chain is corrupted, unwinding stops early and diagnostics degrade.
- The non-protected path does not capture the full trace immediately, so host-side unwind logic must still be correct.

## Test/build signals
- Behavior changes substantially under `CONFIG_PKVM_STACKTRACE`.
- The split between local unwind and metadata-only export is a strong runtime signal of whether protected KVM is active.
