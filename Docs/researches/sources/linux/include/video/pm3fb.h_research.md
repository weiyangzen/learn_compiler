# Research: sources/linux/include/video/pm3fb.h

## Purpose
`pm3fb.h` defines 3DLabs GLINT Permedia3 framebuffer register offsets, bitfields, ioctl constants, FIFO/register sizes, and helper macros for video, RAMDAC, overlay, core rendering, local/framebuffer buffers, texture, and 2D setup units.

## Important APIs/Data Structures
The public surface is a large macro catalog. Major groups include control/status registers, bypass aperture modes, memory control, video timing/control, video overlay setup/scaling/filtering, RAMDAC direct and indexed registers, clock controls, core rendering registers, framebuffer/local-buffer read/write modes, pixel size, render mode, texture registers, 2D setup registers, fill aliases, sync/filter/statistic registers, `PM3FBIO_RESETCHIP`, `PM3_FIFO_SIZE`, `PM3_REGS_SIZE`, and `PM3_MAX_PIXCLOCK`.

## Control Flow
A driver initializes control/status and memory registers, programs video timings and `PM3VideoControl`, configures RAMDAC pixel size/color format/cursor/clock, sets framebuffer write/read modes, and uses render or 2D setup registers for accelerated operations. Overlay flow configures overlay mode, base addresses, stride, source/destination dimensions, scaling deltas, and update/enable bits. Synchronization uses FIFO space, sync registers, and wait-for-completion style registers.

## Dependencies
The header is macro-only and has no includes. Consumers provide MMIO accessors, ioctl plumbing, and integer types used in macro arguments.

## Integration Points
It integrates with the pm3fb driver's mode setting, RAMDAC programming, acceleration, hardware cursor, overlay, reset ioctl, and low-level FIFO/register access. Constants such as `PM3_REF_CLOCK`, max pixel clock, and FIFO size connect clock calculation and command scheduling to hardware limits.

## Risks
The macros mix direct registers, indexed RAMDAC registers, core tags, aliases, and computed field builders; using the wrong access method can misprogram hardware. Scaling delta macros divide by destination size and assume nonzero arguments. Many field builders mask but do not validate semantic ranges. Reset ioctl value is driver ABI and must remain stable.

## Test/Build Signals
Build signals are successful pm3fb compilation and ioctl constant use. Runtime signals include display timing lock, RAMDAC clock/pixel format setup, palette/cursor behavior, overlay scaling correctness, acceleration completion, FIFO not overflowing, and reset ioctl restoring a usable chip state.
