# Research: sources/linux/drivers/media/usb/gspca/touptek.c

## Purpose

`touptek.c` is a gspca sub-driver for ToupTek UCMOS / AmScope MU microscope cameras, with active USB support for `0547:6801`. It exposes raw Bayer `V4L2_PIX_FMT_SGRBG8` frames at 800x600, 1600x1200, and 3264x2448. The driver configures an MT9E001-like sensor register map over a vendor control protocol, handles the device's bulk frame stream, and provides V4L2 exposure, master gain, red balance, and blue balance controls.

## Important APIs/Data Structures

- `struct sd` embeds `struct gspca_dev`, tracks the byte count accumulated for the current frame in `this_f`, and stores red/blue balance control pointers.
- `struct cmd` packages a 16-bit register value and 16-bit register index for register table writes.
- `vga_mode[]` lists three raw Bayer modes and their exact `sizeimage` values.
- Register macros name exposure, PLL, frame geometry, read mode, scaling, gain, reset, and grouped-parameter-hold addresses.
- `GAIN_MAX` bounds gain math at 511, while `gainify()` maps linear-ish gain values into the sensor's low/medium/high gain-bit encoding.
- `BULK_SIZE` is `0x4000`; full-size packets are treated as intermediate bulk frame chunks and short reads as frame terminators or sync loss.
- `val_reply()` validates the device's one-byte vendor-control acknowledgement, expected to be `0x08`.

## Control Flow

Probe calls `sd_probe()`, which delegates to `gspca_dev_probe()`. `sd_config()` installs the three raw Bayer modes and forces gspca bulk transfer behavior: four URBs, `BULK_SIZE` packet size, and `cam.bulk = 1`.

`sd_start()` clears the current-frame byte count and calls `configure()`. `configure()` first sends a key request that disables the device's XOR-style command obfuscation by selecting a zero key, replays several vendor challenge/control packets, then calls `configure_encrypted()`. `configure_encrypted()` applies common clock/reset/grouped-parameter setup, calls `configure_wh()` for mode-specific crop/output/timing registers, and finishes with additional reset/PLL/mode-select writes.

`configure_wh()` branches by active width. For each supported width it programs sensor crop start/end values and `REG_READ_MODE`, then writes scaling disabled, output size, frame length, and line length. Unknown widths set `usb_err = -EINVAL`.

Frame assembly is handled by `sd_pkt_scan()`. A full `BULK_SIZE` packet starts or continues a frame and increments `sd->this_f`. A short packet ends a frame only if accumulated bytes plus the short length exactly equals the advertised `sizeimage`; otherwise the current frame is discarded and byte accounting resets.

Controls enter `sd_s_ctrl()` only while streaming. Exposure is scaled by active width before being written twice to `REG_COARSE_INTEGRATION_TIME_`. Master gain updates both green channels. Blue and red balance controls compute a channel gain from the master gain plus balance factor, clamp to `GAIN_MAX`, pass through `gainify()`, and write the corresponding color-gain register.

## Dependencies

The file depends on gspca core definitions and callbacks from `gspca.h`, Linux USB control/bulk infrastructure, V4L2 pixel formats and control helpers, and kernel module registration. Device operation depends on the vendor-specific control requests `0x0B`, `0x16`, and `0x01`, the expected one-byte acknowledgement protocol, and the camera's bulk endpoint behavior where short reads delimit frames.

## Integration Points

- `device_table[]` binds `0547:6801` for the supported ToupTek UCMOS08000KPB / AmScope MU800 class device; many related product IDs are documented but commented out.
- `sd_desc` registers `.config`, `.init`, `.init_controls`, `.start`, and `.pkt_scan`; there is no explicit stop hook.
- `sd_init_controls()` creates standard V4L2 controls for exposure, gain, blue balance, and red balance.
- Module registration is manual through `module_init(sd_mod_init)` and `module_exit(sd_mod_exit)`, wrapping `usb_register()` and `usb_deregister()`.
- Pixel format integration presents raw Bayer frames directly; user space is responsible for demosaicing.

## Risks

- The driver has no known in-band frame sync beyond short bulk reads. Missed packets desynchronize frame accounting and force discard.
- `sd_pkt_scan()` treats any non-`BULK_SIZE` packet as an end condition; unusual USB chunking or controller behavior could cause false discards.
- Gain conversion and color balance math are explicitly approximate and clipped to avoid potentially unsafe high gain settings.
- `setexposure()` scales exposure differently by mode and rejects unknown widths, so adding modes requires synchronized updates to exposure scaling and geometry programming.
- The configuration sequence includes reverse-engineered challenge/key comments and opaque register writes; small changes could break device startup.
- `reg_w_buf()` does not stop early on `usb_err`, but `reg_w()` itself records errors and later writes keep using the shared error state.
- Only one USB ID is active despite many likely related devices, reducing coverage and making accidental enablement of adjacent products risky without hardware tests.

## Test/Build Signals

- Compile-time guard `#if MAX_NURBS < 4` enforces enough gspca URBs for the driver's bulk streaming assumptions.
- Build coverage should catch duplicated register macro definitions only as warnings if enabled; the file intentionally repeats several MT9E001-like names.
- Runtime startup should show valid acknowledgements from `reg_w()` and successful key/challenge replay, followed by complete frames whose byte count equals the selected `sizeimage`.
- Mode tests should cover all three advertised resolutions, exposure changes in each mode, gain/red/blue controls, and frame discard behavior after intentionally short or missing bulk packets.
