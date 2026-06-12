# Research: sources/linux/drivers/gpu/drm/vboxvideo/vboxvideo.h

## Purpose
Defines the VirtualBox VBVA graphics protocol structures, constants, command ids, ring buffer layout, screen flags, capabilities, mode hints, pointer shape format, and input mapping records.

## Important APIs/Data Structures
- Defines `vbva_cmd_hdr`, `vbva_record`, `vbva_buffer`, host flags, config query structs, display info structs, enable structs, pointer shape, caps, mode hints, input mapping, and cursor position.
- Constants cover ring sizes, command ids, host-to-guest events, config indexes, cursor capabilities, screen flags, and capability bits.

## Control Flow
- Driver code fills these packed protocol structures into HGSMI buffers or VRAM ring buffers and the VirtualBox host consumes them.

## Dependencies
- Depends on exact ABI-compatible packed layout and shared constants with the VirtualBox host implementation.

## Integration Points
- Included by guest helper, mode, IRQ, and HGSMI modules to exchange display, cursor, command, and hint data.

## Risks
- Typos or layout changes in packed structs can break host communication.
- Large ring-buffer constants and partial record flags are part of flow control between guest and host.

## Test/Build Signals
- Runtime signals include accepted VBVA commands, correct mode hints, cursor data parsing, and dirty rectangle processing.
