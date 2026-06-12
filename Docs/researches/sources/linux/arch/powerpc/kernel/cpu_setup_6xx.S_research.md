# Research: sources/linux/arch/powerpc/kernel/cpu_setup_6xx.S

## Purpose
Contains low-level setup, save, and restore routines for classic Book3S 6xx/7xx/74xx-family CPUs, including cache/HID programming, FPU register initialization, and CPU-state save-restore support.

## Important APIs/Data Structures
- Key macros: CS_HID0, CS_HID1, CS_HID2, CS_MSSCR0, CS_MSSSR0, CS_ICTRL, CS_LDSTCR, CS_LDSTDB
- Assembly entry points/labels: _GLOBAL(__setup_cpu_603), _GLOBAL(__setup_cpu_604), _GLOBAL(__setup_cpu_750), _GLOBAL(__setup_cpu_750cx), _GLOBAL(__setup_cpu_750fx), _GLOBAL(__setup_cpu_7400), _GLOBAL(__setup_cpu_7410), _GLOBAL(__setup_cpu_745x), _GLOBAL(__init_fpu_registers), cpu_state_storage

## Control Flow
Per-CPU entry labels such as `__setup_cpu_603`, `__setup_cpu_750`, and `__setup_cpu_745x` branch through shared helpers that program HID/MSSCR/cache control state according to the processor family. The file also defines `__save_cpu_setup` and `__restore_cpu_setup`, which snapshot and replay selected CPU control registers through the `cpu_state_storage` area, making the code relevant to suspend, power management, or firmware transitions.

## Dependencies
- Includes: #include <linux/linkage.h>, #include <asm/processor.h>, #include <asm/page.h>, #include <asm/cputable.h>, #include <asm/ppc_asm.h>, #include <asm/asm-offsets.h>, #include <asm/cache.h>, #include <asm/mmu.h>, #include <asm/feature-fixups.h>
- Notable compile-time symbols: CS_HID0, CS_HID1, CS_HID2, CS_MSSCR0, CS_MSSSR0, CS_ICTRL, CS_LDSTCR, CS_LDSTDB, CS_SIZE

## Integration Points
Consumes generated offsets from `asm/asm-offsets.h`, feature fixup machinery, cache and MMU register definitions, and the generic CPU-spec table that selects the correct setup label. It feeds broader early boot and CPU-resume flows.

## Risks
Incorrect register programming can destabilize caches, speculation, or interrupt behavior across only a subset of old cores. Save/restore mismatches are particularly risky because they may surface only after suspend-like transitions.

## Test/Build Signals
Build signals come from `CONFIG_PPC_BOOK3S_32`. Runtime confidence requires boot and resume testing across representative 603/604/750/74xx hardware or emulated configurations.
