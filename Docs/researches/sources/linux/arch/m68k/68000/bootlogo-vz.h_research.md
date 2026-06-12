# Research: sources/linux/arch/m68k/68000/bootlogo-vz.h

## Purpose
This header packages a large built-in bitmap used as a boot splash asset for the m68k 68000 platform variant that expects a 640x480 image. It is data-only: there are no functions, conditionals, or logic beyond exposing the image dimensions and the raw byte payload.

## Important APIs/Data Structures
`splash_width` and `splash_height` define the intended raster dimensions as preprocessor constants.
`bootlogo_bits[]` is the core exported object: a global `unsigned char` array annotated with `__aligned(16)` from `<linux/compiler.h>`, which requests 16-byte alignment for consumers that copy or DMA the bitmap efficiently.
The file acts like a generated asset blob rather than a normal interface header. Its effective API is the presence, size contract, and symbol name of `bootlogo_bits`.

## Control Flow
There is no runtime control flow in this file. Build-time inclusion causes the compiler to emit the aligned byte array into the object file of whichever translation unit includes it. Runtime behavior is entirely driven by external display or splash code that reads the dimensions and streams `bootlogo_bits` to framebuffer memory.

## Dependencies
The only direct include is `<linux/compiler.h>`, needed for the `__aligned(16)` attribute macro.
The header has no local includes and no compile-time guards shown in the file body, so its safe use depends on disciplined inclusion from a single implementation unit.

## Integration Points
This file is intended to be included by board or framebuffer initialization code that wants a built-in splash asset.
The symbol naming mirrors `bootlogo.h`, so platform-specific code likely chooses one asset header at compile time rather than linking both indiscriminately.
The 640x480 dimensions imply coupling to LCD or framebuffer setup code that can accept that resolution and bit layout; consumers must already know the pixel packing and how many bits per pixel the blob represents.

## Risks
Because this is a header that defines storage, including it from more than one C file would produce multiple definitions of `bootlogo_bits`.
The file does not describe encoding, palette, or compression metadata, so consumers must already agree on the raster format; format drift would fail silently as corrupted display output.
Its size is large relative to normal headers, which increases compile time, object size, and review difficulty.
If consumers assume width and height alone are sufficient, they may still mishandle stride or bit ordering because those properties are implicit in the byte stream.

## Test/Build Signals
The file is syntactically simple and should compile anywhere that provides `<linux/compiler.h>` and accepts GNU-style alignment attributes.
There are no self-tests, assertions, or build guards verifying the byte count matches `640x480`, so correctness is inferred from successful rendering on target hardware.
Useful external signals would be successful single-definition linkage, framebuffer splash rendering at boot, and absence of alignment-related faults in low-level display paths.
