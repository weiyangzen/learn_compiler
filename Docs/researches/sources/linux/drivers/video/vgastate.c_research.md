# Research: sources/linux/drivers/video/vgastate.c

## Purpose
This file saves and restores VGA adapter state for drivers that temporarily take over VGA hardware. It preserves mode registers, DAC color map, text memory, and font planes depending on requested flags.

## Important APIs/Data Structures
The exported APIs are `save_vga(struct vgastate *state)` and `restore_vga(struct vgastate *state)`. Internal `struct regstate` stores saved font planes, text planes, color map, attribute/CRTC/GFX/SEQ register blocks, and misc register. Helper functions handle VGA text memory, mode registers, color map, and cleanup.

## Control Flow
`save_vga()` allocates `regstate`, optionally saves the color map, allocates a combined register block and saves mode registers, and if font/text saving is requested maps VGA memory, allocates buffers, blanks the screen, switches planes, reads font/text data, restores registers, and unmaps memory. `restore_vga()` restores mode registers first, maps memory to restore font/text planes, restores color map, then frees all saved state. Failure paths call `vga_cleanup()` and return nonzero.

## Dependencies
The implementation depends on low-level VGA register accessors, fbdev `struct vgastate`, vmalloc/kzalloc, `ioremap()` of legacy VGA memory, and module exports.

## Integration Points
`vt8623fb.c` uses these APIs to save the existing VGA console state on first open and restore it on final release. Other VGA fbdev drivers can use the same mechanism.

## Risks
The code manipulates legacy VGA plane and sequencer state directly and assumes readable/writable DAC and VGA memory windows. Allocation failures leave the save operation failed and cleaned up. `restore_vga()` consumes and frees `state->vidstate`, so callers must not restore twice without saving again.

## Test/Build Signals
Build signals are `EXPORT_SYMBOL(save_vga)` and `EXPORT_SYMBOL(restore_vga)`. Runtime validation is preserving text console fonts, text contents, mode registers, and cmap across a driver takeover/release cycle.
