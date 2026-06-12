# Research: sources/linux/drivers/media/usb/gspca/spca506.c

## Purpose

`spca506.c` is the GSPCA subdriver for SPCA506-based USB video capture devices that use an SAA7113-compatible analog video decoder path. It configures raw `V4L2_PIX_FMT_SPCA505` capture modes, initializes bridge registers and decoder I2C state, tracks video norm/input internally, starts and stops capture, exposes analog image controls, and scans SPCA50X packet headers into raw frames.

## Important APIs and Data Structures

- `struct sd` embeds `struct gspca_dev` and stores `norme` and `channel`, the driver's cached video standard and input channel.
- `vga_mode` exposes five raw SPCA505-format frame sizes from 160x120 through 640x480; mode `.priv` values drive bridge size programming.
- `SAA7113_*` constants name decoder registers for brightness, contrast, saturation, hue, and I2C base address.
- `reg_r()` and `reg_w()` wrap USB vendor reads/writes.
- `spca506_Initi2c()` and `spca506_WriteI2c()` implement bridge-mediated writes to the SAA7113 path. `spca506_WriteI2c()` polls a status register up to 60 times.
- `spca506_SetNormeInput()` encodes NTSC/PAL/SECAM and composite/S-video channel selection into bridge and decoder registers, then updates the cached `sd` fields.
- `spca506_Setsize()` writes compression and geometry registers for each mode.
- `setbrightness()`, `setcontrast()`, `setcolors()`, and `sethue()` write decoder registers and then trigger luminance/chrominance update through register `0x09`.

## Control Flow

`sd_config()` publishes the shared raw mode table. `sd_init()` writes a long bridge setup sequence, initializes PAL/composite input zero, then writes a full SAA7113 decoder register set through the I2C helpers.

`sd_start()` repeats much of the bridge and decoder setup, configures additional bridge registers, selects a size by switching on the selected mode `.priv`, enables compression/size state, starts capture with USB/control writes, reads a status register, restores the cached norm/channel with `spca506_GetNormeInput()` and `spca506_SetNormeInput()`, and returns success.

`sd_stopN()` disables streaming and clears bridge reset/control registers. `sd_pkt_scan()` follows the same packet convention as SPCA505: `data[0] == 0` starts a new frame after a 10-byte header, `0xff` drops the packet, and other packets append payload after one byte.

`sd_init_controls()` creates brightness, contrast, saturation, and hue controls. `sd_s_ctrl()` applies them only while streaming by writing SAA7113 registers.

## Dependencies

- GSPCA core for probing, mode and control integration, frame assembly, and power-management callbacks.
- Linux USB core for vendor control transfers.
- V4L2 for standard controls, raw SPCA505 pixel format metadata, and video-standard constants used by `spca506_SetNormeInput()`.
- SAA7113 register behavior is assumed by the driver but implemented manually rather than through a separate decoder subdevice.

## Integration Points

The USB ID table binds three product IDs to the same behavior. `sd_desc` is the GSPCA integration point. Userspace sees a raw SPCA505-format device with analog-style brightness, contrast, saturation, and hue controls, but the file does not expose full V4L2 tuner/input selection callbacks; norm and channel are internal cached state.

The bridge size programming depends on the V4L2 mode `.priv` values. The decoder programming depends on the cached `sd->norme` and `sd->channel`, which are initialized internally and restored at stream start.

## Risks

- `spca506_WriteI2c()` has no delay in its busy poll loop and does not report timeout explicitly to callers.
- USB control wrappers ignore return values, so many initialization failures are invisible to higher layers.
- `norme` is stored in `char` even though `spca506_SetNormeInput()` accepts a `__u16` standard mask; larger V4L2 standard masks may truncate in the cached field.
- Packet scanner assumes minimum packet length and does not mark dropped packets as discarded.
- The driver manually programs a video decoder rather than using a shared media subdevice, so decoder behavior is difficult to validate generically.

## Test and Build Signals

- Build signal: compile with GSPCA, V4L2 standard constants, and SPCA505 pixel format support.
- Probe/init signal: the long USB and I2C initialization sequence should complete without USB stalls.
- Start signal: each mode `.priv` value should select the intended size programming path.
- Streaming signal: raw frames should assemble correctly from 10-byte-header start packets and one-byte-header continuation packets.
- Control signal: brightness, contrast, saturation, and hue should update SAA7113 registers while streaming.
