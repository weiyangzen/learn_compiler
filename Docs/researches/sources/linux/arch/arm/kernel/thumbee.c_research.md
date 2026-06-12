# Research: sources/linux/arch/arm/kernel/thumbee.c

## Purpose
This file adds minimal ARM ThumbEE support by preserving the TEEHBR register across thread lifecycle events and advertising the ThumbEE HWCAP.

## Important APIs/data structures
- Register accessors: `teehbr_read()`, `teehbr_write()`.
- Thread notifier callback: `thumbee_notifier()`.
- Initialization: `thumbee_init()`.
- Notifier object: `thumbee_notifier_block`.

## Control flow
At late init, `thumbee_init()` checks CPU architecture and `PFR0` capabilities. If ThumbEE is supported, it logs support, sets `HWCAP_THUMBEE`, and registers a thread notifier.

The notifier clears TEEHBR on thread flush and on thread switch saves the current thread’s ThumbEE state then restores the incoming thread’s saved state.

## Dependencies
- ARM cpuid feature registers and `elf_hwcap`.
- Thread notifier infrastructure from `<asm/thread_notify.h>`.

## Integration points
- Hooks into the generic ARM thread notifier chain exported by `process.c`.
- Exposes userspace capability information via `elf_hwcap`.

## Risks
- ThumbEE is niche and state-save bugs would be hard to notice without specialized workloads.
- Requires correct notifier ordering relative to other thread state transitions.

## Test/build signals
- Runtime signals are the `ThumbEE CPU extension supported.` log and presence of `thumbee` in exported HWCAP-based feature reporting.
