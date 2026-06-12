# Research: sources/linux/drivers/media/pci/cx25821/cx25821-medusa-reg.h

## Purpose
Defines Medusa video decoder, monitor, bypass, display, AFE, pin, and encoder register offsets used for cx25821 video front-end programming over I2C.

## Important APIs/data structures
- Base decoder A registers include `MODE_CTRL`, `OUT_CTRL1`, `OUT_CTRL_NS`, timing, luma/chroma, scaler, comb, noise, and soft-reset controls.
- Decoder B-H register groups repeat the same shape at successive offsets.
- Encoder registers `DENC_A_REG_*` and `DENC_B_REG_*` support monitor/composite output setup.
- Byte-level procamp aliases such as `VDEC_A_BRITE_CTRL`, `VDEC_A_CNTRST_CTRL`, `VDEC_A_USAT_CTRL`, `VDEC_A_VSAT_CTRL`, and `VDEC_A_HUE_CTRL` target low bytes within decoder control registers.

## Control flow
No executable flow. The header is a register map. The Medusa video code performs control flow by adding `0x200 * decoder` or `0x100 * encoder` to selected constants.

## Dependencies
No runtime dependencies. Consumers need I2C read/write helpers able to access 16-bit register offsets and 32-bit values.

## Integration points
`cx25821-medusa-video.c` uses these constants to initialize NTSC/PAL standards, enable blue field output, configure monitor/DENC routing, set scaler values, and apply brightness/contrast/hue/saturation.

## Risks
Register maps are brittle: a wrong offset silently writes the wrong hardware function. There is a suspicious `VDEC_H_INT_STAT_MASK` offset of `0x1E1E`, unlike the aligned pattern used by other decoders. Byte-level aliases rely on the I2C helper and hardware accepting unaligned low-byte-style addresses.

## Test/build signals
Build validates symbol availability. Runtime signals are successful Medusa initialization, correct PAL/NTSC timing, stable decoder output, and responsive V4L2 controls.
