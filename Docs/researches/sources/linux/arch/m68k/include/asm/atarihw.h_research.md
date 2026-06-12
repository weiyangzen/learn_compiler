# Research: sources/linux/arch/m68k/include/asm/atarihw.h

## Purpose
This is the core Atari machine hardware map for m68k Linux. It centralizes machine-type detection, hardware-capability flags, NVRAM helpers, DMA cache-maintenance policy, and MMIO structure definitions for the major Atari custom devices.

## Important APIs/Data Structures
Key globals include `atari_mch_cookie`, `atari_mch_type`, `atari_switches`, `atari_rtc_year_offset`, `atari_dont_touch_floppy_select`, and `atari_SCC_reset_done`. `struct atari_hw_present` underpins `ATARIHW_SET` and `ATARIHW_PRESENT`. The file defines `MACH_IS_*` helpers and a long list of MMIO structures such as `SHIFTER_ST`, `SHIFTER_TT`, `VIDEL`, `DMA_WD`, `TT_DMA`, `TT_5380`, `CODEC`, `BLITTER`, `SCC`, `DSP56K_HOST_INTERFACE`, `MFP`, `TT_SCU`, `TT_RTC`, `ACIA`, `TT_DMASND`, `TT_MICROWIRE`, and `MSTE_RTC`. It also exposes `atari_nvram_*` APIs and the inline `dma_cache_maintenance()`.

## Control Flow
The main procedural logic is `dma_cache_maintenance()`, which decides whether to push or clear cache lines based on transfer direction, machine type, and CPU snooping behavior. Otherwise, control flow is hardware-driven: machine code probes cookies, sets capability bits, then drivers access the exported MMIO structs directly.

## Dependencies
The header depends on `linux/types.h`, `asm/bootinfo-atari.h`, `asm/kmap.h`, `linux/mm.h`, and `asm/cacheflush.h`. It also depends on external CPU feature macros such as `CPU_IS_060`.

## Integration Points
Nearly every Atari-specific subsystem integrates here: video, sound, floppy, SCSI/ACSI/IDE, SCC serial, DSP, microwire, MFP interrupt logic, RTC/NVRAM, and DMA paths.

## Risks
This file is the platform backbone, so layout or constant mistakes have wide blast radius. The many volatile struct overlays also rely on exact hardware spacing, and the machine-specific cache logic is subtle enough that regressions can show up only under DMA load.

## Test/Build Signals
Good signals are successful compilation of Atari platform code and correct runtime behavior of MMIO-heavy subsystems, especially DMA, video, serial, and NVRAM access.
