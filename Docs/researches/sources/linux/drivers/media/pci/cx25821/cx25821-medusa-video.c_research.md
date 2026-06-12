# Research: sources/linux/drivers/media/pci/cx25821/cx25821-medusa-video.c

## Purpose
Programs the cx25821 Medusa video decoder/encoder subsystem over I2C: video standard, scaling, blue-field behavior, monitor/DENC routing, and V4L2 procamp controls.

## Important APIs/data structures
- Public functions include `medusa_video_init`, `medusa_set_videostandard`, `medusa_set_resolution`, `medusa_set_brightness`, `medusa_set_contrast`, `medusa_set_hue`, and `medusa_set_saturation`.
- Internal helpers initialize NTSC/PAL register sets, program PAL comb filters, enable blue field output, map procamp ranges, convert signed values to two's complement, and set decoder display durations.
- Uses decoder IDs from `cx25821-medusa-defines.h` and register offsets from `cx25821-medusa-reg.h`.

## Control flow
`medusa_video_init` disables auto source selection and master switching, sets decoder display durations, routes monitor/DENC and bypass paths, configures AFE clock output and pins, then calls `medusa_set_videostandard`. Standard selection chooses PAL for PAL BG/DK norms and NTSC otherwise. NTSC/PAL initialization loops over all decoders, programs mode/timing/subcarrier/VIP/misc/DFE/blue-field registers, then loops over encoders to program DENC timing and subcarrier values. Resolution maps selected widths to scaler constants and writes either one decoder or all decoders. Procamp controls validate 0-10000 input ranges, map them to signed or unsigned byte ranges, preserve upper register bits, and write the low byte.

## Dependencies
Depends on `cx25821.h`, Medusa headers, bit helpers, V4L2 norm flags via the parent device state, and `cx25821_i2c_read/write` on bus 0.

## Integration points
Called from core setup after I2C registration. V4L2 video standard and control ioctls in `cx25821-video.c` call these functions to update hardware.

## Risks
Many I2C writes overwrite `ret_val`, so earlier failures can be hidden by later success. Some blue-field cases for decoders E-H select registers then immediately return, leaving those decoders unmodified. `convert_to_twos` ignores `bits_len` and uses an 8-bit temporary. A comment notes a known duration bug now hard-coded to zero due to missing documentation.

## Test/build signals
Build requires all Medusa register/control symbols. Runtime signals are no failed Medusa init log from core, correct NTSC/PAL output dimensions, working brightness/contrast/hue/saturation controls, and stable blue-field/no-video behavior.
