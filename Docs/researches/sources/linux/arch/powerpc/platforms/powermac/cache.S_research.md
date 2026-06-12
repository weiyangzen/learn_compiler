# Research: sources/linux/arch/powerpc/platforms/powermac/cache.S

## Purpose
This assembly unit provides the low-level cache shutdown path used before PowerMac sleep, PMU-driven CPU frequency changes, and 32-bit CPU offlining. Its main export, `flush_disable_caches`, selects CPU-specific routines that flush and disable L1, L2, and optional L3 caches while code execution is constrained to safe memory regions.

## Important APIs and Data Structures
- `flush_disable_caches`: top-level entry point. On non-`CONFIG_PPC_BOOK3S_32` builds it returns immediately.
- `flush_disable_75x`: G3 and early G4 path using `HID0`, `L2CR`, ROM or RAM displacement loads, and explicit invalidation loops.
- `flush_disable_745x`: 745x path with extra hardware-flush handling for L2/L3 and a documented workaround for buggy hardware flush behavior.
- Feature fixup macros such as `BEGIN_FTR_SECTION` and `END_FTR_SECTION_IFSET(...)` select code for `CPU_FTR_SPEC7450`, `CPU_FTR_L2CR`, `CPU_FTR_ALTIVEC`, and `CPU_FTR_L3CR`.

## Control Flow
`flush_disable_caches` branches by CPU feature: 745x first, then generic L2CR-equipped parts, then the common L1-only helper. The 75x path disables interrupts and data relocation, stops Altivec streams and DPM, displacement-flushes memory, toggles `HID0` bits to invalidate L1, then locks, flushes, disables, and invalidates L2 before restoring `MSR`. The 745x path similarly sanitizes `MSR`, stops prefetch streams, performs extra displacement and `dcbf` flushing, walks cache ways via `LDSTCR`, then uses hardware-assisted L2 and optional L3 flush bits before finally disabling L1 data cache and restoring `MSR`.

## Dependencies
- PowerPC special-purpose registers: `MSR`, `HID0`, `L2CR`, `L3CR`, `MSSCR0`, `LDSTCR`.
- PPC assembly support headers: `processor.h`, `ppc_asm.h`, `cputable.h`, `feature-fixups.h`.
- Callers in sleep and CPU management code rely on it being safe with relocation disabled and with code executing from cache/L1-sensitive regions.

## Integration Points
- `sleep.S` calls `flush_disable_caches` before placing the CPU into sleep or offline loops.
- The file is tightly coupled to platform power-management flows described in comments: sleep, PMU cpufreq transitions, and SMP CPU offlining.
- `_ASM_NOKPROBE_SYMBOL` marks the key routines as unsuitable for probes, which matters for kernel instrumentation.

## Risks
- The code intentionally carries hardware-specific workarounds for 750FX and some 745x revisions; changing flush order or code placement can reintroduce silent corruption.
- It executes with `DR` and `EE` disabled, so any fault or bad register programming is fatal.
- Comments note dependence on reading ROM at `0xfff00000`; this assumption is platform-specific.

## Test/Build Signals
- Compiled only for `CONFIG_PPC_BOOK3S_32`; otherwise the top-level symbol is a stub.
- Feature-fixup sections indicate runtime patching based on CPU capability bits, so build validation should include the 75x and 745x configurations.
- There are no self-tests in the file; practical signals are successful suspend/resume, cpufreq transitions, and CPU hotplug/offline behavior on affected machines.
