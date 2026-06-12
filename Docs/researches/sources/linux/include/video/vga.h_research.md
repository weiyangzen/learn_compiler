# Research: sources/linux/include/video/vga.h

## Purpose
This header provides common standard VGA register constants, state-save flags, and inline I/O/MMIO helper functions used by framebuffer and console drivers.

## Important APIs/Data Structures
Macro groups define VGA framebuffer physical base/size, port addresses, register counts, CRTC/attribute/sequencer/graphics indexes, bit masks, 16-bit write packing, and save/restore flags (`VGA_SAVE_*`). `struct vgastate` describes saved VGA mode/font/text/colormap state. External APIs are `save_vga` and `restore_vga`. Inline helpers provide generic and direct I/O/MMIO access: `vga_r`, `vga_w`, `vga_w_fast`, plus CRTC, sequencer, graphics, and attribute register helpers with `io` and `mm` variants.

## Control Flow
Callers initialize a `vgastate`, set flags for which resources to preserve, then call `save_vga` before changing VGA hardware and `restore_vga` afterward. Register access helpers write an index port and read/write the paired data port; generic helpers choose MMIO if `regbase` is non-NULL, otherwise use legacy I/O ports when `CONFIG_HAS_IOPORT` is available.

## Dependencies
The header includes Linux types/I/O helpers, `<asm/vga.h>`, and byteorder definitions. I/O-port helpers are conditional on `CONFIG_HAS_IOPORT`; little-endian builds enable packed 16-bit index/value writes through `VGA_OUTW_WRITE`.

## Integration Points
It integrates with VGA text/graphics console, legacy framebuffer drivers, mode save/restore paths, and hardware drivers that need standard VGA register access alongside device-specific registers.

## Risks
Attribute-controller accesses have flip-flop semantics that callers must respect outside these simple helpers. Packed `outw` writes are endian-dependent. On systems without I/O ports, callers must provide a valid MMIO `regbase`. Saving fonts/text/colormap requires correct memory window base and size.

## Test/Build Signals
Build signals include successful compilation for both `CONFIG_HAS_IOPORT` and MMIO-only configurations. Runtime signals include successful save/restore around mode switches, correct CRTC/sequencer/graphics/attribute register reads and writes, and no access faults on systems without legacy VGA I/O ports.
