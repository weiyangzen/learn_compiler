# Research: sources/linux/arch/sh/kernel/cpu/sh3/swsusp.S

## Purpose
This assembly file implements SH suspend-to-disk save and resume primitives: copying restored pages back into place, saving CPU register state into `swsusp_arch_regs_cpu0`, and restoring that state on resume.

## Important APIs/data structures
- `swsusp_arch_resume`: resume entry point that replays `restore_pblist` and restores registers.
- `swsusp_arch_suspend`: suspend entry point that snapshots register state and calls `swsusp_save`.
- External data/labels: `restore_pblist`, `swsusp_arch_regs_cpu0`, `restore_regs`, `save_low_regs`, `save_regs`, `swsusp_save`.
- `PBE_*` offsets and `SWSUSP_ARCH_REGS_SIZE`: layout contracts from included headers.

## Control flow
- `swsusp_arch_resume` switches to a scratch stack, iterates `restore_pblist`, copies each saved page back to its original address, then calls `restore_regs` and returns with `rte` into the restored kernel context.
- `swsusp_arch_suspend` saves `pr`, `sp`, `r8`, and `sr`, switches register banks to capture both banked and unbanked registers into `swsusp_arch_regs_cpu0`, then jumps to `swsusp_save`.
- On the resume side of `swsusp_save`, control returns to `swsusp_call_save`, which restores basic state and reports success.

## Dependencies
- SH register-bank semantics and exception return instructions.
- Common save/restore helpers from `entry.S` and suspend core data structures from generic swsusp code.
- Kbuild only includes this file when `CONFIG_HIBERNATION` is enabled.

## Integration points
- Listed by both SH-3 and SH-4 backend makefiles for hibernation-enabled builds.
- Reuses `restore_regs` from `entry.S`, so suspend and exception return share low-level register semantics.
- Generic swsusp core invokes these assembly entry points during image save/restore.

## Risks
- Register-bank handling is delicate; mistakes can corrupt state across resume.
- Copy-loop or scratch-stack bugs can destroy the resumed image before diagnostics are available.
- Shared use by multiple CPU backends means regressions affect all SH hibernation users.

## Test/build signals
- Build signal is correct assembly and linkage only in hibernation builds.
- Runtime validation requires successful suspend-to-disk and resume on hardware.
- Resume corruption, hangs after image restore, or lost registers are the main failure modes.

