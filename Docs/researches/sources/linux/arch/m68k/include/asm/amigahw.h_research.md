# Research: sources/linux/arch/m68k/include/asm/amigahw.h

## Purpose
This is the central Amiga hardware description header for m68k Linux. It exposes machine capability flags, custom-chip register layouts, CIA register layouts, Chip RAM helpers, and RTC layouts used across Amiga-specific drivers and machine setup code.

## Important APIs/Data Structures
Important globals include `amiga_chipset`, `amiga_eclock`, `amiga_colorclock`, `amiga_chip_size`, and `amiga_vblank`. `struct amiga_hw_present` provides the machine capability bitmap behind `AMIGAHW_SET` and `AMIGAHW_PRESENT`. `struct CUSTOM` models the custom chip register block, `struct CIA` models the CIA peripherals, and `struct tod3000` / `struct tod2000` describe RTC bitfields. Access macros like `amiga_custom`, `ciaa`, `ciab`, `zTwoBase`, `ZTWO_PADDR`, and `ZTWO_VADDR` are the low-level MMIO entry points. Memory-management APIs include `amiga_chip_init`, `amiga_chip_alloc`, `amiga_chip_alloc_res`, `amiga_chip_free`, and `amiga_chip_avail`.

## Control Flow
Most usage is direct register access through volatile structs. The only inline behavior here is `amifb_video_off()`, which checks chipset type and programs display timing registers plus `amiga_audio_min_period` to quiesce video while allowing higher audio rates.

## Dependencies
The header depends on `linux/ioport.h`, `asm/bootinfo-amiga.h`, and Amiga-specific chipset constants such as `CS_ECS` and `CS_AGA` supplied elsewhere.

## Integration Points
Framebuffer, audio, floppy, serial, RTC, interrupt, Zorro, PCMCIA, and Amiga machine-detection code all depend on this file. It is effectively the common MMIO schema for Amiga m68k support.

## Risks
The header relies on exact hardware packing and fixed physical offsets; any mismatch breaks drivers globally. The bitfield-heavy RTC structs are especially sensitive to compiler and layout assumptions, even though this style is historically common in arch code.

## Test/Build Signals
Direct signals are successful compilation of Amiga platform code and correct runtime behavior of custom-chip drivers, Chip RAM allocation, CIA access, RTC reads, and framebuffer/video-off paths.
