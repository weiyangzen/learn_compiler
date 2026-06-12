# Research: sources/linux/drivers/media/usb/stk1160/stk1160-reg.h

## Purpose
Register map header for the STK1160 USB capture chip. It names control, video-position, decimation, serial/I2C, PLL, timing, AC97/I2S, and EEPROM-related register offsets and bit masks.

## Important APIs/Data Structures
- General control registers include `STK1160_GCTRL`, `STK1160_RMCTL`, and `STK1160_POSVA/POSV_*`.
- Video sizing/decimation registers include `STK1160_DCTRL`, `STK1160_DMCTRL_*`, `STK116_CFSPO_*`, and `STK116_CFEPO_*`.
- I2C/serial bus registers include `STK1160_SICTL_*`, `STK1160_SBUSW_*`, and `STK1160_SBUSR_*`.
- Audio registers include `STK1160_AC97CTL_*`, `STK1160_AC97_ADDR`, `STK1160_AC97_CMD`, and `STK1160_I2SCTL`.

## Control Flow
No runtime flow exists in this header. The constants are consumed by core, V4L2, I2C, video, and AC97 code when programming the chip through USB control transfers.

## Dependencies
Depends only on kernel bit helpers such as `BIT()` through included users. It is included by local STK1160 implementation files.

## Integration Points
Acts as the shared hardware contract for all STK1160 source files. Register names are used in USB register helpers, I2C transactions, video crop/format programming, input selection, and AC97 setup.

## Risks
Incorrect offsets or bit definitions can cause silent hardware misconfiguration. Several aliases point to byte lanes within wider logical registers; callers must write the correct byte order and not assume contiguous multi-byte writes are atomic.

## Test/Build Signals
Compilation catches only missing macro names. Functional validation requires probe, input switching, format changes, I2C decoder detection, and AC97 setup on real hardware or a faithful USB test harness.
