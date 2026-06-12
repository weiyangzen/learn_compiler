# Research: sources/linux/drivers/media/i2c/ccs/smiapp-reg-defs.h

## Purpose
This header is a register definition catalog for generic MIPI CCS, SMIA, and SMIA++ compliant camera sensors. It gives the driver code symbolic names for sensor registers and register bit values, with each register encoded through the V4L2 CCI register helpers so call sites can carry both address and width information.

## Important APIs and Data Structures
The file exposes preprocessor constants rather than functions or structs. Register address macros use `CCI_REG8`, `CCI_REG16`, and `CCI_REG32` from `<media/v4l2-cci.h>`, and several floating-point capability registers add `CCS_FL_FLOAT_IREAL` to the encoded CCI register value.

Important register groups include identity registers, frame and data format descriptors, mode control, CSI signalling, analogue and digital gain, PLL and clocking limits, frame timing, crop and scaler controls, compression and test pattern registers, data transfer interfaces, correction and EDOF controls, flash and actuator controls, and capability registers. Bit and enum-style macros define common values such as `SMIAPP_IMAGE_ORIENTATION_HFLIP`, `SMIAPP_MODE_SELECT_STREAMING`, `SMIAPP_CSI_SIGNALLING_MODE_CSI2`, pixel orders, frame descriptor masks, scaling capability, and binning capability.

## Control Flow
There is no executable control flow. The only sequencing is logical: the file first defines register addresses, then bit definitions and enumerated values, and finally closes the include guard. Runtime behavior depends on other driver code choosing these macros when reading capabilities, configuring modes, programming timing, or starting streaming.

## Dependencies
The header depends on `<linux/bits.h>` for `BIT()` and `<media/v4l2-cci.h>` for typed CCI register encodings. It also assumes `CCS_FL_FLOAT_IREAL` is visible from included CCS/CCI context when floating-point style capability registers are used.

## Integration Points
This file integrates with CCS/SMIA sensor drivers that use V4L2 CCI accessors. It is intended to be included by implementation files that read sensor capabilities, set image orientation, configure CSI-2 output, control gain and exposure, program frame size and crop/scaler state, and switch mode select between standby and streaming.

## Risks
The definitions are broad and hardware-contract sensitive: an incorrect width macro or address changes how CCI accessors perform I2C transactions. The parameterized register macros, such as descriptor and binning subtype accessors, rely on callers respecting the documented index ranges. Bit masks for descriptor fields also need to stay aligned with the CCS/SMIA register layout or downstream parsing can silently misclassify embedded, dummy, black, dark, or visible pixels.

## Test and Build Signals
Build signal is primarily compile-time: users of the header should compile when the CCI helpers and CCS flag definitions are available. Runtime test signals come from a CCS/SMIA sensor probing correctly, reading identity and capability registers, successfully programming mode/timing registers, and entering `SMIAPP_MODE_SELECT_STREAMING` without invalid CCI transaction widths.
