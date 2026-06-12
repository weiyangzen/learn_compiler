# Research: sources/linux/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg.c

## Purpose

This file implements the V4L2 mem2mem driver for the i.MX8QXP/i.MX8QM JPEG encoder and decoder. It negotiates JPEG/raw formats, parses JPEG headers for decode source changes, builds hardware descriptors, handles per-job interrupts/timeouts, and registers encoder or decoder video nodes based on device-tree compatible data.

## Important APIs/Data Structures

- `mxc_formats[]` lists JPEG and raw formats, including 8-bit and 12-bit BGR/ABGR/YUV/gray variants with plane counts, subsampling, precision, and alignment.
- `struct mxc_jpeg_src_buf` extends source buffers with parse results, DHT requirement, and parse error state.
- `struct mxc_jpeg_ctx`, `struct mxc_jpeg_dev`, and `struct mxc_jpeg_slot_data` from `mxc-jpeg.h` hold per-context, per-device, and descriptor/DMA state.
- `mxc_jpeg_ioctl_ops`, `mxc_jpeg_qops`, `mxc_jpeg_fops`, and `mxc_jpeg_m2m_ops` expose V4L2 operations.
- `mxc_jpeg_enc_cfg_ops_v0` and `_v1` handle two hardware encoder configuration styles.

## Control Flow

Probe determines encode or decode mode from `nxp,imx8qxp-jpgenc` or `nxp,imx8qxp-jpgdec`, maps registers, requests IRQ, gets clocks, attaches optional power domains and SRAM pool, registers V4L2/mem2mem/video objects, and chooses encoder config ops from hardware version.

Open initializes default queue parameters, controls, delayed timeout work, and m2m queues. Output buffer preparation parses JPEG markers for decoder mode, detects DHT needs, validates component IDs, computes capture format/size, and may emit source-change events. `mxc_jpeg_device_run()` validates buffers, handles pending source changes, allocates slot descriptors, enables wrapper/slot/IRQ, configures encode or decode descriptors, starts hardware, and schedules a timeout. The IRQ reads slot status, handles config phases or DHT injection chains, sets payloads, completes buffers, disables IRQ, and finishes the m2m job.

## Dependencies

The file depends on V4L2 mem2mem, V4L2 JPEG helper parsing, V4L2 events, vb2 DMA-contig, clocks, runtime PM, power domains, optional SRAM gen_pool allocation, and low-level helpers from `mxc-jpeg-hw.c`.

## Integration Points

Userspace integrates through multi-planar V4L2 mem2mem queues, encoder/decoder commands, EOS and source-change events, selection/crop APIs, and JPEG quality control for encode mode. Device-tree selects encoder vs decoder instances and optional `slot`/`sram` resources.

## Risks

The driver supports only tested single-slot behavior despite hardware slot capability. JPEG parsing and component-ID patching mutate source data assumptions and are sensitive to malformed streams. Descriptor chains for decoder DHT injection and encoder config phases must match interrupt sequencing. Timeout cleanup resets hardware and returns both buffers with error, so races with IRQ completion are protected by `hw_lock`.

## Test/Build Signals

Build signals include `CONFIG_VIDEO_IMX8_JPEG` linking this file with `mxc-jpeg-hw.o` and `V4L2_JPEG_HELPER`. Runtime signals include video node registration as `mxc-jpeg-enc` or `mxc-jpeg-dec`, successful format enumeration, source-change events on decoder header parse, `FRMDONE` interrupts, correct output payload size, and no delayed-work timeout warnings.
