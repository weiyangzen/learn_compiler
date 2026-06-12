# Research: sources/linux/drivers/media/usb/gspca/etoms.c

## Purpose
This file implements the Etoms ET61x151 gspca subdriver for USB cameras using either a PAS106 sensor or a TAS5130CXX-style sensor. It exposes Bayer SBGGR8 capture modes and provides basic image controls plus a simple auto-gain loop.

## Important APIs/Data Structures
The private `struct sd` stores the selected sensor, auto-gain state, and a delayed auto-gain counter. `vga_mode` and `sif_mode` describe the format tables selected by `id->driver_info`. Register helpers `reg_r()`, `reg_w_val()`, `reg_w()`, `i2c_w()`, and `i2c_r()` abstract vendor USB and sensor I2C operations. `sd_desc` connects control initialization, streaming hooks, packet scan, and `dq_callback`.

## Control Flow
Probe calls `sd_config()`, which chooses SIF modes for PAS106 and VGA/QVGA mode for TAS5130CXX. `sd_init()` and `sd_start()` replay sensor-specific initialization sequences, then `et_video()` toggles streaming through GPIO. `sd_pkt_scan()` parses the Etoms packet header: sequence `0x3f` closes the previous frame and starts the next one after a 30-byte header, regular packets append data after an 8-byte prefix, and zero-length payloads discard the current frame. `do_autogain()` runs after dequeues and adjusts PAS106 green gain from luma registers.

## Dependencies
The driver depends on gspca frame assembly, V4L2 controls, vendor USB control messages, and PAS106 sensor register semantics. It uses `gspca_dev->usb_buf` for both register and I2C emulation traffic.

## Integration Points
USB IDs `102c:6151` and `102c:6251` select sensor behavior through `driver_info`. Controls map brightness, contrast, saturation, and autogain to register writes. The gspca core supplies ISOC URBs, calls `sd_pkt_scan()` per packet, and invokes `do_autogain()` through `dq_callback`.

## Risks
Most initialization values are undocumented hardware constants. Several USB helpers ignore return codes and do not set `usb_err`, so failures can be silent. Packet length is read from packet bytes without checking the incoming `len` before indexing. Auto-gain reads device state while frames are being dequeued, so control and streaming timing changes can affect image stability.

## Test/Build Signals
Build signal is successful compilation of the Etoms subdriver against gspca. Runtime checks should include probe for both USB IDs, successful mode enumeration for PAS106 and TAS paths, streaming without frame overflow, control changes while streaming, and stable auto-gain behavior with `D_FRAM` debug enabled.
