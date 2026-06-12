# Research: sources/linux/drivers/media/pci/cx25821/cx25821-medusa-defines.h

## Purpose
Defines small Medusa decoder identifiers and generic constants used by the cx25821 Medusa video setup code.

## Important APIs/data structures
- Decoder IDs `VDEC_A` through `VDEC_H` map to integer values 0-7.
- `END_OF_SEQ` is `0xF`.
- `MAX_REGISTRY_SZ` is defined as `40;`.

## Control flow
No runtime flow is present; this is a constants-only header.

## Dependencies
None beyond the preprocessor. It is included by `cx25821-medusa-video.h`.

## Integration points
`cx25821-medusa-video.c` uses the decoder IDs to select per-decoder register offsets and display-duration registers.

## Risks
`MAX_REGISTRY_SZ` includes a trailing semicolon in the macro body, which can surprise expression contexts. Decoder IDs assume exactly eight decoders and match the `0x200 * decoder` register spacing used in the Medusa implementation.

## Test/build signals
Compilation validates macro expansion in current use sites. Runtime behavior depends on decoder IDs matching the hardware register layout.
