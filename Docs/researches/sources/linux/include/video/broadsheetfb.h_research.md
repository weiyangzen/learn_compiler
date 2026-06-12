# Research: sources/linux/include/video/broadsheetfb.h

## Purpose
This internal video header defines command/register constants and board hooks for the Broadsheet e-paper framebuffer driver.

## Important APIs/Data Structures
Command macros cover initialization, register reads/writes, image load, update, wait, and waveform info operations. `broadsheetfb_par` stores framebuffer state, MMIO pointers, and panel data. `broadsheet_board` supplies board-specific setup, cleanup, command/data writes, wait, and power hooks.

## Control Flow
The driver uses board callbacks to send command/data sequences, load image regions, wait for display engine readiness, and trigger full or partial updates.

## Dependencies
It depends on framebuffer driver structures and board-specific GPIO/MMIO implementations supplied outside the header.

## Integration Points
It integrates with e-paper panel board files/platform drivers and the broadsheet framebuffer implementation.

## Risks
E-paper update sequencing is timing-sensitive. Incorrect board callbacks or wait handling can leave the controller busy or produce incomplete refreshes.

## Test/Build Signals
Signals include driver build, successful controller initialization, image load/update commands completing, and visible framebuffer refresh on target hardware.
