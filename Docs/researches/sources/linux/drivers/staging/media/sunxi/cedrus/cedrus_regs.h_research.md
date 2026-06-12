# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_regs.h

## Purpose
This header defines Cedrus Video Engine register offsets, bit fields, field-packing helpers, and codec-specific register maps for MPEG, H.265, H.264/VP8, ISP-like paths, and AVC encoding-related blocks.

## Important APIs/Data Structures
The central helper is `SHIFT_AND_MASK_BITS(v, h, l)`. Register definitions cover global engine mode/reset/primary output registers, MPEG decode registers, H.265 decode registers and SRAM offsets, H.264/VP8 shared registers, and additional VE/ISP/AVC offsets.

## Control Flow
There is no executable control flow. The macros are expanded by codec and hardware source files to form exact MMIO values for `cedrus_write()` and masks for `cedrus_read()` status checks.

## Dependencies
It depends on Linux bit macro conventions such as `BIT()` and `GENMASK()` being available through included kernel headers in users.

## Integration Points
Every Cedrus implementation file that touches hardware registers includes this header. Codec files rely on the register layout to translate V4L2 stateless controls into hardware state.

## Risks
Bitfield errors are high-impact because they can corrupt hardware programming without compile-time detection. Some register groups are shared between H.264 and VP8, so changes can affect multiple codecs. Address-base macros drop low address bits and require correct DMA alignment.

## Test/Build Signals
Compilation validates macro syntax. Runtime validation requires successful decode across all codecs, correct output formats, interrupt status recognition, and no hardware timeouts.
