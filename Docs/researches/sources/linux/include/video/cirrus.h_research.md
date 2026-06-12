# Research: sources/linux/include/video/cirrus.h

## Purpose
This header defines Cirrus Logic GD54xx/Picasso framebuffer register offsets and bit fields used for VGA extension and blitter control.

## Important APIs/Data Structures
It provides sequencer, CRTC, graphics-controller, attribute, blitter, color compare, and miscellaneous register constants, plus flags for unlock/extension, cursor, pitch, blit dimensions, raster ops, transparency, and direction.

## Control Flow
Driver code unlocks extended registers, configures display/mode registers, and programs blitter registers for accelerated framebuffer operations.

## Dependencies
It is a pure hardware-definition header and relies on driver code for port/MMIO access and VGA sequencing.

## Integration Points
It integrates with Cirrus framebuffer drivers for classic PCI/Amiga graphics cards and acceleration paths.

## Risks
Some scratch registers are marked as do-not-access; accidental use can destabilize hardware. Legacy VGA sequencing order matters for register changes.

## Test/Build Signals
Signals include framebuffer driver compilation, mode set success, cursor/display behavior, and accelerated copy/fill correctness on supported Cirrus devices.
