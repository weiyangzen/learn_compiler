# Research: sources/linux/drivers/staging/sm750fb/sm750_hw.c

## Purpose
`sm750_hw.c` contains the SM750 hardware-facing implementation for PCI BAR mapping, chip initialization, display output routing, CRTC mode programming, palette writes, blanking, drawing-engine reset/wait, and panning.

## Important APIs/Data Structures
Exported functions include `hw_sm750_map()`, `hw_sm750_inithw()`, `hw_sm750_output_set_mode()`, `hw_sm750_crtc_check_mode()`, `hw_sm750_crtc_set_mode()`, `hw_sm750_set_col_reg()`, `hw_sm750le_set_blank()`, `hw_sm750_set_blank()`, `hw_sm750_init_accel()`, `hw_sm750le_de_wait()`, `hw_sm750_de_wait()`, and `hw_sm750_pan_display()`. The file uses `struct sm750_dev`, `struct lynxfb_crtc`, and `struct lynxfb_output`.

## Control Flow
Mapping requests the MMIO PCI region, maps 2 MiB of registers, sets drawing-engine base addresses, sets global `mmio750`, detects chip type, sizes video memory through the DDK, and maps VRAM write-combining. Initialization fills default clocks, calls the DDK chip init routine, handles CRT power and panel type, performs SM750LE DVI setup through software I2C, and initializes acceleration if enabled. Mode programming sets 2D format, converts fb timings to DDK mode parameters, programs panel or CRT framebuffer registers, and sets pixel format bits.

## Dependencies
The file depends on Linux PCI/MMIO APIs, optional MTRR-related headers through included context, `sm750.h`, `ddk750.h`, and `sm750_accel.h`. It relies heavily on DDK functions and `peek32()`/`poke32()` register accessors.

## Integration Points
`sm750.c` calls mapping and initialization from PCI probe, mode functions from fbdev callbacks, blanking from `fb_blank`, panning from `fb_pan_display`, and acceleration reset during hardware init/resume. `ddk750_swi2c.c` is reached during SM750LE DVI initialization.

## Risks
Only PCI region 1 is requested, while VRAM is mapped from BAR 0 without a matching request here. Busy waits use very large software loops. `hw_sm750_pan_display()` ORs new address bits into existing framebuffer-address registers rather than replacing the address field, which can preserve stale bits. Register programming assumes DDK structure layout compatibility and valid timing inputs.

## Test/Build Signals
Build validation includes compiling all DDK and SM750 files together. Runtime signals include successful PCI probe, valid MMIO/VRAM mappings, display output after initialization, accepted mode changes, correct blanking DPMS behavior, palette updates, acceleration not timing out, and panning moving to the requested framebuffer offset.
