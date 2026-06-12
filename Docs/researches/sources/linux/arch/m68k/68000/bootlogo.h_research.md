# Research: sources/linux/arch/m68k/68000/bootlogo.h

## Purpose
This header embeds the default 160x160 boot logo bitmap for the m68k 68000 tree. It serves as a compact built-in art asset that early boot or LCD code can reference without depending on a filesystem or late userspace image loading.

## Important APIs/Data Structures
`bootlogo_width` and `bootlogo_height` publish the nominal bitmap dimensions.
`bootlogo_bits[]` is a global `unsigned char` array containing the raster payload, aligned to 16 bytes via `__aligned(16)`.
As with other generated bitmap headers, the practical interface is the symbol contract rather than callable functions.

## Control Flow
The file has no executable control flow. Inclusion causes the compiler to emit the byte array into one object file, after which other code can read the dimensions and consume the bitmap during board bring-up or splash drawing.

## Dependencies
The only direct dependency is `<linux/compiler.h>` for `__aligned(16)`.
There are no header guards visible in the file body and no helper macros besides the dimension constants, so build hygiene depends on controlled inclusion patterns.

## Integration Points
Board-specific screen initialization code can include this header and copy `bootlogo_bits` into a framebuffer or ROM-backed splash pipeline.
The identical `bootlogo_bits` symbol name used by sibling asset headers suggests mutual exclusivity at integration time; code must select one boot logo source per translation unit or rename symbols externally.
The smaller 160x160 size makes this asset a plausible default logo for low-resolution displays or centered blit paths, while larger boards may switch to the `bootlogo-vz.h` variant.

## Risks
Defining a non-`static` global array in a header creates a multiple-definition hazard if the header is included in more than one C source.
The raw byte stream does not document pixel format, endianness, or stride semantics, so incorrect consumer assumptions can produce visually wrong output without compilation failure.
Since the array appears generated and dense, manual edits are error-prone and hard to review.
There is no compile-time validation that the array length matches the declared dimensions or expected bits-per-pixel layout.

## Test/Build Signals
Build success requires only Linux compiler attribute support and a single translation unit owning the emitted array.
The strongest runtime signal is correct boot-logo rendering on hardware or emulation using the intended framebuffer path.
Linker multiple-definition errors would immediately indicate misuse of this header, while malformed on-screen output would indicate format mismatch rather than parser or control-flow bugs in this file itself.
