# Research: sources/linux/drivers/video/fbdev/kyro/STG4000Ramdac.c

## Purpose

This file programs the STG4000 RAMDAC and primary display surface. It sets pixel format, primary stride/size, pixel PLL, cursor defaults, video window defaults, burst control, CRC state, and digital video port defaults.

## Important APIs/Data Structures

- `InitialiseRamdac()` configures the RAMDAC for 16 bpp or 32 bpp display modes and calculates the actual pixel clock.
- `DisableRamdacOutput()` clears the graphics stream enable bit.
- `EnableRamdacOutput()` sets the graphics stream enable bit.
- Static globals `STG_PIXEL_BUS_WIDTH` and `REF_CLOCK` provide bus and reference-clock constants for stride and PLL calculations.

## Control Flow

`InitialiseRamdac()` first ensures the DAC is not held in reset, then clears and writes the `DACPixelFormat` primary pixel format field. It rejects unsupported depths. It derives bus transfer divisor from physical pixel depth, programs `DACPrimSize` with height, width, and stride fields, and calls `ProgramClock()` to produce PLL `F/R/P` values and actual pixel clock.

After writing `DACPLLMode`, it resets primary base address, disables and clears cursor registers, clears video window start/end, border color, CRC trigger, and digital video port fields, and writes a fixed graphics/overlay burst control value. Output enable/disable helpers only modify `DACStreamCtrl`.

## Dependencies

The file depends on `video/kyro.h`, `STG4000Reg.h`, and `STG4000Interface.h`. It uses `ProgramClock()` from `STG4000InitDevice.c` and register/bit macros from the register header.

## Integration Points

`fbdev.c` calls `InitialiseRamdac()` as part of `kyro_dev_video_mode_set()`, after stopping VTG and before setting timing generator values. It calls output disable/enable around both mode setting and overlay viewport updates.

## Risks

Only 16 and 32 bpp are accepted, matching `fbdev.c` validation. Width must interact correctly with bus divisor; unusual widths can produce size/stride fields that do not match allocated framebuffer layout. Pixel clock output is overwritten with the actual programmed value, so callers must accept adjusted clocks.

## Test/Build Signals

Build signals include successful linkage to `ProgramClock()`. Runtime signals include stable display at 16 and 32 bpp modes, correct line stride, no hardware cursor residue, and clean blanking/unblanking through `DACStreamCtrl`.
