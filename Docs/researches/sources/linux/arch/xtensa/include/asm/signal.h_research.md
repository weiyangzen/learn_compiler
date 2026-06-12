# Research: sources/linux/arch/xtensa/include/asm/signal.h

## Purpose
- Adds the kernel-side Xtensa signal ABI glue on top of the UAPI signal definitions.

## Important APIs/Data Structures
- `__ARCH_HAS_SA_RESTORER` and inclusion of `asm/sigcontext.h` for kernel-side signal-frame code.

## Control Flow
- Mostly declarative; it tells generic signal code that Xtensa supplies `sa_restorer` semantics and an arch-specific saved-context layout.

## Dependencies
- Depends on `uapi/asm/signal.h` and `asm/sigcontext.h`.

## Integration Points
- Consumed by Xtensa signal delivery and rt-sigreturn support in the kernel syscall and exception-return paths.

## Risks
- Signal trampolines are ABI-facing; even a small declaration mismatch can break userspace unwind or restore logic.

## Test/Build Signals
- Build signal is successful compilation of signal-frame code; runtime signal is correct signal setup and restoration.
