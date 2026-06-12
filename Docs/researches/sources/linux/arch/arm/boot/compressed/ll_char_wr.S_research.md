# Research: sources/linux/arch/arm/boot/compressed/ll_char_wr.S

## Purpose
Implements `ll_write_char`, a low-level framebuffer/text rendering helper that draws an 8-row character glyph into a linear display buffer in 1bpp, 4bpp, or 8bpp modes.

## Important APIs/Data Structures
The main API is `ENTRY(ll_write_char)`. Important data objects are the local relocation table `LC0`, the external geometry/font symbols `bytes_per_char_h`, `video_size_row`, `acorndata_8x8`, and `con_charconvtable`, plus the `.bss`-allocated `con_charconvtable` buffer.

## Control Flow
The routine computes the glyph offset, resolves display metadata relative to the current image, and branches by bytes-per-character mode. `Lrow1bpp` writes pre-expanded bytes directly, `Lrow4bpplp` uses nibble expansion tables with color multiplication, and `Lrow8bpplp` expands high and low nibbles into adjacent pixels. Each path iterates across the eight stored rows and returns through the stacked link register.

## Dependencies
Depends on `<linux/linkage.h>`, `<asm/assembler.h>`, and a set of externally provided font/layout symbols. It is tightly coupled to the Acorn-style 8x8 font data and to the console/pixel conversion tables expected by the ARM low-level video code.

## Integration Points
This function sits below any higher-level console/debug code that wants to draw characters before the full kernel graphics stack exists. The allocated `con_charconvtable` is a shared data buffer other low-level display setup code can populate.

## Risks
The code assumes fixed glyph height, specific table formats, and valid framebuffer stride information. Because it is handwritten assembly with multiple pixel-depth paths, subtle register or addressing mistakes would corrupt the display buffer or render incorrect glyphs.

## Test/Build Signals
Assembly and link success require the external font/geometry symbols to exist. Runtime signals are visual: early console characters must render correctly across supported pixel formats, and the function must not scribble outside the expected framebuffer rows.
