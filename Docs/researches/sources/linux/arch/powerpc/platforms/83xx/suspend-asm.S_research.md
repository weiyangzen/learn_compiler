# Research: sources/linux/arch/powerpc/platforms/83xx/suspend-asm.S

## Purpose
This assembly file implements deep-sleep entry and resume for MPC83xx systems that support powered-off core sleep. It saves CPU/MMU state, writes a resume cookie for firmware, repositions IMMR mappings, enters sleep, and restores state on resume.

## Important APIs/Data Structures
The main entry point is `mpc83xx_enter_deep_sleep`. `mpc83xx_sleep_save_area` stores register state using a fixed layout (`SS_*` offsets). `mpc83xx_deep_resume` restores the saved context after firmware returns control.

## Control Flow
Deep-sleep entry saves early RAM contents, HID/debug/BAT/segment/SPRG/timebase/MSR/LR/general registers, disables machine checks, establishes temporary BAT mappings for current and default IMMR space plus RAM, flushes caches, writes the firmware wakeup magic and resume pointer into low memory, resets Local Access Window BARs, optionally aborts if a wake event is already pending, moves IMMR back to its default location, chooses low-vs-high flash mapping, and finally sets `MSR_POW` to sleep. On resume, `mpc83xx_deep_resume` disables translation, invalidates TLB/cache state, reloads all saved CPU/MMU state, restores low memory words, resets the timebase/decrementer, and returns with `rfi`.

## Dependencies
Depends on low-level PowerPC MMU/BAT semantics, firmware cooperation with the wakeup cookie protocol, `KERNELBASE`, and the C-side suspend code that chooses when to call it.

## Integration Points
Called from `suspend.c` only for deep-sleep capable 83xx platforms. It coordinates with firmware and with the saved register values captured in the C suspend path.

## Risks
This is highly fragile low-level code: it manipulates BATs, IMMR relocation, flash mapping, cache state, and low memory conventions directly. Any mismatch with firmware expectations or silicon behavior can leave the system unrecoverable.

## Test/Build Signals
Build signals are successful assembly of the deep-sleep entry/resume symbols. Runtime validation is real deep-sleep suspend/resume on supported hardware.
