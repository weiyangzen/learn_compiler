# Research: sources/linux/arch/arm/boot/compressed/piggy.S

## Purpose
Embeds the compressed kernel payload blob into the decompressor image and exports the byte-range symbols used by the inflater.

## Important APIs/Data Structures
Exports `input_data` and `input_data_end` in the `.piggydata` section. The core mechanism is the assembler `.incbin "arch/arm/boot/compressed/piggy_data"` directive.

## Control Flow
There is no runtime control flow; the file contributes static binary data to the final image. At runtime, `misc.c` and `head.S` treat the symbol pair as the source range for compressed input and for the trailing embedded inflated-size metadata.

## Dependencies
Depends on the build generating `arch/arm/boot/compressed/piggy_data` before assembly. It is placed by `vmlinux.lds.S` into the `.piggydata` output section.

## Integration Points
This file is the bridge between build-time compression and boot-time decompression. `get_inflated_image_size` in `head.S` and `do_decompress` in `misc.c` both rely on the exported range.

## Risks
If the payload file is missing, malformed, or the metadata trailer format changes, early boot fails before the kernel can print much diagnostic output. The section placement also needs to stay consistent with the linker script’s size calculations.

## Test/Build Signals
Successful assembly means the generated `piggy_data` artifact exists. Runtime success is indicated when `do_decompress` can consume the range and the inflated-size trailer read by `head.S` matches the actual output image.
