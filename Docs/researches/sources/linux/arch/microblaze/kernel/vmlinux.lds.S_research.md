# Research: sources/linux/arch/microblaze/kernel/vmlinux.lds.S

## Purpose
Defines the MicroBlaze kernel linker layout, including text, FDT blob reservation, SDA/SBSS handling, init sections, interrupt-vector section, and page-aligned BSS/end markers.

## Important APIs/Data Structures
Declares `OUTPUT_ARCH(microblaze)`, `ENTRY(microblaze_start)`, symbols such as `_text`, `_etext`, `_fdt_start`, `_fdt_end`, `_sdata`, `_edata`, `__ivt_start`, `__ivt_end`, `__bss_start`, `__bss_stop`, and `_end`, and uses generic section macros like `HEAD_TEXT`, `TEXT_TEXT`, `RO_DATA`, `RW_DATA`, and `INIT_TEXT_SECTION`.

## Control Flow
The linker script places the kernel at `CONFIG_KERNEL_START`, emits head text first, reserves a fixed 64 KiB blob area for a linked-in or copied-in FDT, arranges small-data regions with ABI-required contiguity, lays out percpu and init sections, exposes the `.init.ivt` range for vector copying, aligns BSS to page size, and ends with `DISCARDS`.

## Dependencies
Depends on architecture page/cache/thread constants and the generic Linux linker-script macros.

## Integration Points
Boot assembly and setup code consume many of the exported symbols directly, especially FDT, IVT, BSS, and end-of-image markers.

## Risks
Any layout change affects early assembly that hardcodes assumptions about symbol placement, BSS clearing, and vector copying. The fixed 64 KiB FDT reservation is a hard architectural contract here.

## Test/Build Signals
Build signal is successful final link plus correct exported section symbols. Boot success validates that early assembly matched this layout.
