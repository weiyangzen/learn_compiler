# Research: sources/linux/arch/x86/kernel/fpu/internal.h

## Purpose
This header provides small internal FPU utility wrappers and declarations shared across the x86 FPU implementation files.

## Important APIs/data structures
- `use_xsave()` and `use_fxsr()`: feature-test wrappers for the common save/restore paths.
- `WARN_ON_FPU()`: debug-aware assertion macro that compiles away when `CONFIG_X86_DEBUG_FPU` is disabled.
- External declarations for `init_fpstate`, `fpstate_init_user()`, and `fpstate_reset()`.

## Control flow
- The header contains no runtime control flow beyond inline feature checks and conditional assertion expansion.

## Dependencies
- CPU feature helpers and debug configuration from the surrounding x86 FPU subsystem.

## Integration points
- Included by `core.c`, `init.c`, `regset.c`, and `signal.c` to keep low-level feature checks and debug assertions consistent.

## Risks
- Although small, these wrappers influence many hot paths; inconsistent feature checks here would fragment behavior across the subsystem.
- The `WARN_ON_FPU` build-time elision means some bugs only surface in debug builds.

## Test/build signals
- Build impact is broad because most FPU implementation files include this header.
- `CONFIG_X86_DEBUG_FPU` materially changes runtime assertion coverage.
