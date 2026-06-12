# Research: sources/linux/sound/soc/fsl/fsl_easrc.h

## Purpose

`fsl_easrc.h` is the private register and data-layout header for the NXP eASRC driver. It maps the hardware register file, defines bitfield helpers, constants, firmware record formats, DMA-buffer metadata, data-format descriptors, context-slot metadata, and private state consumed by `fsl_easrc.c`.

## Important APIs/Data Structures

- Register address macros cover per-context write/read FIFOs, context control, prefilter/resampler coefficient memory, ratio update registers, interrupt registers, channel-status registers, and debug registers.
- Bitfield helpers cover context enable/stop, watermarks, sample position, endianness, word width, floating-point/integer selection, signedness, prefilter mode, resampler taps, datapath slot channel ranges, FIFO status, ratio registers, IEC958 channel status, and interrupt masks.
- Firmware records are packed as `struct asrc_firmware_hdr`, `struct interp_params`, and `struct prefil_params`.
- `struct fsl_easrc_data_fmt` encodes width, endianness, signedness, floating-point mode, IEC958 framing, sample position, and exponent adjustment.
- `struct fsl_easrc_io_params` carries format, FIFO/interleaving parameters, sample rate, ALSA sample format, and normalized rate.
- `struct fsl_easrc_slot` tracks hardware datapath slot allocation and prefilter memory consumption.
- `struct fsl_easrc_ctx_priv` is the per-ASRC-pair state used during format, ratio, prefilter, and M2M calculations.
- `struct fsl_easrc_priv` is device-private state for slot tables, firmware views, coefficient pointers, IEC958 widths, and firmware-loaded status.

## Control Flow

The header itself has no executable control flow, but its macros define how the C driver builds register writes. Context setup flows through CC/COC format fields, CCE1/CCE2 prefilter and init fields, CIA/COA interleaving fields, DPCS slot assignment fields, ratio low/high registers, and FIFO watermark controls. Firmware loading interprets the header first, then walks interpolation and prefilter arrays using the packed structures.

## Dependencies

It includes ALSA PCM format definitions, i.MX DMA configuration declarations, and `fsl_asrc_common.h` for ASRC direction and pair definitions. It assumes Linux bit helpers such as `BIT()` and `GENMASK()` are available through included kernel headers in users.

## Integration Points

This header is included by `fsl_easrc.c`; its private structs are allocated behind the common ASRC abstractions. The firmware structs define the binary contract between external coefficient firmware and the kernel driver. Register macros are also the interface between ALSA controls, runtime PM restore, PCM configuration, and M2M conversion paths.

## Risks

The packed firmware structs include large fixed coefficient arrays; any mismatch with firmware generation tools changes offsets and can select wrong coefficients. Bitfield macros must match the hardware reference manual exactly because many fields share per-context offsets. The slot/memory constants constrain up to four contexts and two datapath slots per context processor; wrong accounting can overrun prefilter memory. IEC958 sample-position and width encoding must remain aligned with ALSA sample formats.

## Test/Build Signals

Compile signals include successful inclusion by `fsl_easrc.c` with no missing bit helpers or common ASRC types. Runtime signals are indirect: firmware parsing selects expected interpolation/prefilter scenarios, regmap accesses hit legal ranges, context setup writes expected CC/CCE/DPCS values, and IEC958 controls preserve channel-status state.
