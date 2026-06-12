# Research: sources/linux/drivers/media/usb/go7007/s2250-board.c

## Purpose
`s2250-board.c` is the V4L2 I2C subdevice driver for Sensoray 2250/2251 boards used with the GO7007 USB stack. It initializes and controls the board's video decoder and TLV320 audio codec through Sensoray-specific USB vendor requests tunneled over the GO7007 USB context.

## Important APIs/Data Structures
- `struct s2250` stores subdevice state, controls, current standard/input/audio input, associated TLV320 dummy I2C client, and cached register state.
- Register tables `aud_regs`, `vid_regs`, `vid_regs_fp`, and `vid_regs_fp_pal` provide initialization sequences.
- `write_reg()`, `write_reg_fp()`, `read_reg_fp()`, `write_regs()`, and `write_regs_fp()` perform low-level board access.
- Subdevice callbacks implement video routing, standard switching, control writes, pad format adjustment, audio routing, and status logging.
- `s2250_probe()` creates the audio dummy device, initializes controls and hardware, and sets defaults.

## Control Flow
Probe allocates `struct s2250`, binds it as a V4L2 I2C subdevice, creates brightness/contrast/saturation/hue controls, initializes audio and video registers, selects composite video and line-in audio defaults, and performs an extra USB vendor request sequence under the GO7007 USB I2C lock. Video routing writes front-end decoder registers based on composite versus S-Video. Standard switching reloads NTSC/PAL register tables. Control changes update VPX322 brightness, contrast, saturation, and hue registers. Audio routing selects line, mic, or mic boost. Remove unregisters the dummy audio client, subdevice, controls, and state.

## Dependencies
- GO7007 private state, especially `go->hpi_context` containing the USB board context and `i2c_lock`.
- USB control messages via a local copy of the GO7007 vendor-request helper.
- Linux I2C client/driver APIs and V4L2 subdevice/control APIs.
- Sensoray-specific register protocols for regular and "fp" register spaces.

## Integration Points
`go7007-usb.c` lists the Sensoray 2250 board and arranges the I2C/subdevice environment this driver expects. `go7007-v4l2.c` calls subdevice operations for routing, standard changes, format changes, audio routing, and status logging. Audio data still flows through the GO7007 USB/ALSA path; this file configures the analog audio input path.

## Risks
- Low-level register helpers allocate temporary 16-byte buffers per access and rely on USB vendor requests returning specific echo data.
- The file duplicates a GO7007 USB vendor-request helper locally, creating maintenance risk if request semantics change.
- `write_reg_fp()` validates echoed address/value and returns `-EFAULT` on mismatch, so transient USB data issues can abort initialization.
- Probe creates a dummy TLV320 client manually; cleanup ordering must remain correct across partial failures.

## Test/Build Signals
- Build requires GO7007 USB context types, V4L2 subdevice/control support, I2C driver support, and USB APIs.
- Runtime validation includes Sensoray probe success, control creation, default composite/line-in setup, standard switching between NTSC and PAL, and status logging.
- Failure logs include "error initializing audio", "error initializing decoder", "invalid fp write", and "failed fp".
