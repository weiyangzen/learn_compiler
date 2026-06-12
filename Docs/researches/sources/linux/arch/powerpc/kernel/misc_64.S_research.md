# Research: sources/linux/arch/powerpc/kernel/misc_64.S

## Purpose
Contains PPC64-specific assembly helpers for byte-swapping, special real-mode I/O accessors, SCOM operations, and the low-level kexec transition path that hands control from the running kernel to the next image.

## Important APIs/Data Structures
Key symbols include `__bswapdi2`, optional early-debug helpers `rmci_on`/`rmci_off`, platform-specific real-mode byte accessors, `scom970_read`/`scom970_write`, and the kexec path `kexec_wait`, `kexec_smp_wait`, `kexec_sequence`, and supporting real-mode helpers. The file also uses the PACA for hardware CPU IDs and kexec state bookkeeping.

## Control Flow
The lightweight helpers save MSR state, temporarily disable address translation or interrupts as needed, perform the special access, then restore execution state. The kexec path is more involved: secondaries drop into `kexec_wait` until released, `kexec_smp_wait` marks the PACA state and switches to real mode, and `kexec_sequence` switches stacks, disables interrupts, optionally drops the MMU, copies and flushes the target image, releases peer CPUs through `kexec_flag`, optionally clears hash-page-table state via a callback, and finally branches into the new kernel entry with the physical CPU ID.

## Dependencies
Depends on PPC64 register and MMU definitions, kexec support, PACA offsets, platform-specific PMAC/PASEMI/970 support, and copy helpers elsewhere in the architecture code. Many entry points are heavily configuration-gated.

## Integration Points
This file plugs into platform debug support, PMAC firmware access, CPU-frequency drivers, and the generic kexec core. The kexec sequence specifically coordinates with PACA state, secondary CPU startup at absolute address `0x60`, and architecture copy/flush helpers expected by the relocation trampoline.

## Risks
The kexec logic is terminal and state-destructive by design, so subtle bugs here produce hard hangs during reboot-to-kernel rather than recoverable failures. The real-mode I/O and SCOM helpers also assume exact MSR/HID manipulation order; a wrong sequencing can trap in real mode or leave the processor with broken translation state.

## Test/Build Signals
Build signals come from platform feature guards like `CONFIG_PPC_PMAC`, `CONFIG_PPC_PASEMI`, `CONFIG_CPU_FREQ_PMAC64`, and `CONFIG_KEXEC_CORE`. Runtime signals include successful special-register access on supported platforms and clean kexec transitions with secondaries rendezvousing correctly. Failures tend to be catastrophic: hang during reboot, stalled secondaries, or inaccessible platform registers.
