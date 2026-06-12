# Research: sources/linux/arch/x86/power/cpu.c

## Purpose
This file saves and restores architectural CPU state across suspend and hibernation and adds x86-specific quirks for MSR preservation, CPU0 checks, and non-boot CPU handling during resume.

## Important APIs/Data Structures
- Global `saved_context` is the central saved CPU-state structure.
- `save_processor_state()` / `restore_processor_state()` are the exported high-level entry points.
- Internal `__save_processor_state()` and `__restore_processor_state()` handle descriptor tables, control registers, MSRs, FPU, TSS/LDT, per-CPU bases, and vendor-specific state.
- `hibernate_resume_nonboot_cpu_disable()` replaces `play_dead` behavior to avoid MWAIT issues while restoring the hibernation image.
- `msr_build_context()` and related quirk tables collect additional MSRs that must be saved/restored on certain systems.

## Control Flow
- Save path captures IDT/GDT/TR, segments, FS/GS bases, control registers, optional EFER, and dynamically configured MSRs, then stores scheduler clock state.
- Restore path reinstalls control registers and IDT, restores percpu access, reinitializes TSS/LDT/FRED/FPU, restores user-visible segment bases, verifies TSC adjustment, resumes microcode-sensitive state, and finally restores saved MSRs.
- Init-time code installs a PM notifier to ensure CPU0 remains online for suspend/hibernate and separately builds any additional MSR-save context from DMI/CPU matches and speculative-control features.

## Dependencies
- Depends on x86 descriptor-table helpers, FPU code, microcode resume hooks, perf debug store restore, MTRR helpers, and CPU feature matching.
- Resume correctness also depends on assembly restore code in the hibernation files.

## Integration Points
- Used by both ACPI S3-style suspend and hibernation paths.
- Exports save/restore entry points for other legacy consumers on x86_32.

## Risks
- This code manages extremely sensitive architectural state; missing one relevant register can produce subtle post-resume corruption.
- MSR quirk lists are open-ended and rely on platform matching being accurate.
- Resume order matters, especially for percpu GS base, FRED setup, and microcode-relative MSRs.

## Test/Build Signals
- Built with `CONFIG_PM_SLEEP`.
- Runtime evidence includes warnings about CPU0 being offline, logs for special MSR-saving platforms, and successful suspend/hibernate resume behavior.
