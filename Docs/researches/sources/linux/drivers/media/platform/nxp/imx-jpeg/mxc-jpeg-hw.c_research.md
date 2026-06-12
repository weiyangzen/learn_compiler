# Research: sources/linux/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg-hw.c

## Purpose

This file contains low-level register and descriptor helper routines for the i.MX8 JPEG encoder/decoder wrapper. It abstracts debug dumping, wrapper enable/reset, IRQ and slot control, encoder/decoder start modes, quality programming, and descriptor field setup.

## Important APIs/Data Structures

- `print_descriptor_info()`, `print_cast_status()`, and `print_wrapper_info()` provide debug visibility into descriptors and hardware registers.
- `mxc_jpeg_enable_irq()` and `mxc_jpeg_disable_irq()` manipulate per-slot interrupt enable registers.
- `mxc_jpeg_sw_reset()`, `mxc_jpeg_enable()`, `mxc_jpeg_enable_slot()`, and `mxc_jpeg_set_l_endian()` control global wrapper state.
- `mxc_jpeg_enc_mode_conf()`, `mxc_jpeg_enc_mode_go()`, `mxc_jpeg_enc_set_quality()`, and `mxc_jpeg_dec_mode_go()` drive CAST encode/decode control registers.
- `mxc_jpeg_set_bufsize()`, `mxc_jpeg_set_res()`, `mxc_jpeg_set_line_pitch()`, `mxc_jpeg_set_desc()`, and `mxc_jpeg_clr_desc()` fill or submit descriptor state.

## Control Flow

The helpers are called by `mxc-jpeg.c` during job setup and interrupt cleanup. A typical decode path enables the wrapper and slot, sets endian mode, fills a descriptor, submits it with `mxc_jpeg_set_desc()`, and starts decode with `mxc_jpeg_dec_mode_go()`. Encode setup may enter configuration mode, set quality, and start encode mode depending on hardware version.

## Dependencies

The file depends on `mxc-jpeg-hw.h` for register offsets, bit definitions, and `struct mxc_jpeg_desc`. It uses MMIO `readl`/`writel` and kernel device logging.

## Integration Points

All functions are declared in `mxc-jpeg-hw.h` and linked into the combined `mxc-jpeg-encdec` object. `mxc-jpeg.c` owns policy, buffer queues, and job scheduling; this file only performs register/descriptor operations.

## Risks

These helpers write hardware registers directly and generally trust caller-provided slot numbers and descriptor addresses. `mxc_jpeg_enable()` has a polling loop for wrapper enablement; timeout behavior is a key failure point. Descriptor field endian and size assumptions must stay aligned with hardware and DMA allocation constraints.

## Test/Build Signals

Build signals include successful linkage of all helper prototypes against `mxc-jpeg.c`. Runtime signals include debug dumps showing expected descriptor values, wrapper enable succeeding, per-slot IRQs firing, and frame completion without encoder/decoder error status.
