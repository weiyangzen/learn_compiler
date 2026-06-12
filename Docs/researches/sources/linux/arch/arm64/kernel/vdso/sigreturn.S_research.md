# Research: sources/linux/arch/arm64/kernel/vdso/sigreturn.S

## Purpose
- Provides the vDSO signal-return trampoline used when user handlers do not supply `SA_RESTORER`.
- Preserves unwind compatibility conventions for debuggers and language runtimes.

## Important APIs/Data Structures
- `__kernel_rt_sigreturn` is the exported trampoline symbol.
- The trampoline sequence is exactly `mov x8, #__NR_rt_sigreturn; svc #0`.
- A leading `nop` is intentionally preserved for unwinder compatibility.

## Control Flow
- Execution arrives from a `ret` out of a signal handler; the trampoline loads the syscall number for `rt_sigreturn` and traps into the kernel.

## Dependencies
- Depends on arm64 signal ABI, userspace unwind expectations, and the vDSO linker script exporting the symbol.

## Integration Points
- Mapped into every process via the vDSO.
- The kernel references the exported symbol as `VDSO_sigtramp` in the linker script, and unwinders/debuggers recognize the instruction pattern.

## Risks
- The comments make clear this file is intentionally fragile: changing CFI annotations, the NOP, or adding BTI landing pads can break unwinders.
- This is an ABI surface for user runtimes, not just a kernel internal helper.

## Test/Build Signals
- The deliberate absence of `SYM_FUNC_START()` and commented-out `.cfi_*` directives are themselves important compatibility signals.
- Symbol export via the linker script is required for the kernel to locate the trampoline.
