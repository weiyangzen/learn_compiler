# Research: sources/linux/arch/powerpc/kernel/head_64.S

## Purpose
This file is the common 64-bit powerpc kernel entry and early boot assembly for both Book3S server systems and Book3E systems. It defines the first 256-byte real-mode area, primary and secondary CPU entry paths, relocation/copy helpers, secondary-thread startup, TOC repair, and the transition from firmware/bootstrap state into the normal virtual-address kernel.

## Important APIs/Data Structures
- `__start` is the primary kernel entry symbol in the first fixed 256-byte section.
- `__secondary_hold_spinloop` and `__secondary_hold_acknowledge` are shared-memory handoff slots for secondary CPUs waiting for release.
- For Book3S builds, this file includes [exceptions-64s.S](/home/sansha-2/Github/learn_compiler/sources/linux/arch/powerpc/kernel/exceptions-64s.S); for Book3E builds it instead opens text space and later relies on [exceptions-64e.S](/home/sansha-2/Github/learn_compiler/sources/linux/arch/powerpc/kernel/exceptions-64e.S).
- Exported helpers include `book3e_start_thread`, `book3e_stop_thread`, `fsl_secondary_thread_init`, `generic_secondary_smp_init`, `copy_and_flush`, `pmac_secondary_start`, `start_secondary_resume`, and `relative_toc`.
- `start_here_multiplatform` is the common post-relocation entry into broader kernel initialization.
- The main architecture data structures here are PACA pointers, per-CPU stacks (`PACAKSAVE`, `PACAEMERGSP`), and the first-256-byte boot coordination variables.

## Control Flow
- Primary boot enters at `__start`, performs endian fixups, exposes secondary hold variables, and optionally honors relocatable-kernel `__run_at_load`.
- Secondary CPUs may enter `__secondary_hold`, announce themselves through `__secondary_hold_acknowledge`, spin on `__secondary_hold_spinloop`, and jump to the released function pointer when instructed.
- On Book3S, this file includes the full exception-vector implementation inline so the fixed-address layout is preserved.
- Book3E-specific helpers start/stop sibling threads and normalize PIR numbering before feeding into generic secondary initialization.
- `generic_secondary_smp_init` is the shared secondary entry path. It enables 64-bit mode, performs Book3E or Book3S-specific mapping setup, locates the correct PACA from the hardware CPU id, initializes interrupt-disabled state, and eventually reaches common secondary startup.
- `copy_and_flush` is the real-mode copying primitive used during relocatable-kernel movement; it copies cacheline chunks and flushes data/instruction caches as it goes.
- Platform-specific secondary entry exists for PowerMac through `pmac_secondary_start`, which restores CPU settings, installs PACA state, and falls into `__secondary_start`.
- `__secondary_start` calls `early_setup_secondary`, switches to the real kernel stack once the MMU can be enabled, programs SRR0/SRR1 to `start_secondary_prolog`, and returns into relocated mode.
- `relative_toc` repairs `r2` for the current execution location, which is necessary before and after relocation.
- `start_here_multiplatform` is the main post-relocation continuation point that fixes TOC, clears BSS, and continues the broader architecture initialization path.

## Dependencies
- Pulls in a large set of architecture headers for MMU, PACA, IRQ, thread, firmware, and feature-fixup definitions.
- Includes `interrupt_64.S` and one of the exception assembly files, making it the assembly integration hub for 64-bit powerpc boot and interrupt bring-up.
- Calls out to C-side helpers such as `early_setup_secondary`, `start_secondary`, and later common initialization code.

## Integration Points
- This is the first architecture-specific code executed after firmware/bootloader handoff on 64-bit powerpc.
- Directly coordinates with [exceptions-64s.S](/home/sansha-2/Github/learn_compiler/sources/linux/arch/powerpc/kernel/exceptions-64s.S) or [exceptions-64e.S](/home/sansha-2/Github/learn_compiler/sources/linux/arch/powerpc/kernel/exceptions-64e.S) for trap layout.
- Provides the early PACA/stack/TOC environment expected by later C initialization and SMP code.
- Secondary CPU hotplug/resume paths depend on `start_secondary_resume` and the generic secondary machinery here.

## Risks
- The first 256-byte section is size-constrained and externally visible to firmware/startup conventions; edits there are disproportionately risky.
- Secondary CPU sequencing depends on shared real-mode coordination variables and precise assumptions about MMU state across platforms.
- `copy_and_flush` and relocation logic operate while the kernel text may be moving under execution, so instruction ordering and cache handling are critical.
- This file mixes Book3S, Book3E, relocatable, PowerMac, and SMP/hotplug concerns; configuration-specific breakage is a major maintenance risk.

## Test/Build Signals
- Build signals depend on 64-bit powerpc configurations, especially `CONFIG_PPC_BOOK3S`, `CONFIG_PPC_BOOK3E_64`, `CONFIG_SMP`, `CONFIG_RELOCATABLE`, and platform options like `CONFIG_PPC_PMAC`.
- Runtime signals include successful primary boot, correct relocation behavior, usable exception vectors, and successful secondary CPU or secondary-thread startup.
- Regressions usually surface as early hangs, broken SMP bring-up, bad PACA selection, or incorrect TOC-relative addressing after relocation.

