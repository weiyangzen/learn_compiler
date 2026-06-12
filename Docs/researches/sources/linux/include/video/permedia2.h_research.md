# Research: sources/linux/include/video/permedia2.h

## Purpose
`permedia2.h` defines register offsets, RAMDAC indices, flags, pixel/texture/render modes, memory constants, and chip type values for the Permedia2 framebuffer driver.

## Important APIs/Data Structures
The header exposes macro constants for reference/max clocks, register space size, the `PM2TAG(r)` helper, control/status registers, memory registers, video timing registers, RAMDAC direct/indexed registers, core rendering registers, texture/local-buffer/framebuffer modes, synchronization/status bits, aperture modes, memory-bank flags, cursor flags, and `pm2type_t` with `PM2_TYPE_PERMEDIA2` and `PM2_TYPE_PERMEDIA2V`.

## Control Flow
Driver code uses the register offsets to initialize memory and apertures, program screen base/stride and video timings, configure RAMDAC palette/cursor/pixel clock, set framebuffer read/write modes, issue render operations, and poll synchronization or FIFO status. `PM2TAG()` converts core register addresses to FIFO tag values.

## Dependencies
The file is macro-only except for `pm2type_t` and assumes `u32` is defined where `PM2TAG()` is used. It has no includes.

## Integration Points
It integrates with Permedia2 fbdev register access, RAMDAC setup, cursor/palette operations, accelerated fill/blit/render paths, and chip-variant handling between Permedia2 and Permedia2V.

## Risks
The register namespace mixes direct MMIO offsets, indexed RAMDAC registers, and derived FIFO tags, so using the wrong access path can write the wrong device. Several flags are bit-position sensitive and not masked against caller inputs. Clock constants are in KHz, which must match driver calculations.

## Test/Build Signals
Build signals are successful Permedia2 driver compilation using `u32` and `pm2type_t`. Runtime signals include valid pixel clock programming, display enable, palette/cursor updates, render synchronization, and correct handling of Permedia2V RAMDAC indexed registers.
