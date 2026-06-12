# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-reg.h

## Purpose
This header centralizes MxL111SF register addresses, bit masks, and symbolic values used by demod, tuner, GPIO, and PHY code.

## Important APIs/Data Structures
There are no functions or structs. Important definitions include chip ID/revision registers, DVB-T demod TPS/lock/SNR/BER/PER registers, pin mux and MPEG input masks, I2S status/control fields, tuner IF/RF/lock registers, GPIO masks, device mode and tune registers, IDAC masks, SPI mode register, and RF power registers.

## Control Flow
The file has no runtime flow. Its constants drive register read/write decisions in `mxl111sf.c`, `mxl111sf-demod.c`, `mxl111sf-tuner.c`, `mxl111sf-phy.c`, and `mxl111sf-gpio.c`.

## Dependencies
The header is self-contained aside from ordinary C preprocessor use. Consumers must provide register access functions and understand the active register page.

## Integration Points
It is the shared contract that keeps register naming consistent across MXL submodules. Demod status, tuner tune calculations, PHY transport configuration, GPIO masks, and chip detection all depend on these values.

## Risks
Incorrect masks or duplicate register meanings can cause cross-module breakage. Several register addresses are reused for different masked fields, so callers must preserve unrelated bits through read-modify-write helpers. Page-dependent registers require callers to manage page selection correctly.

## Test/Build Signals
Build catches only missing macro names, not wrong values. Runtime validation should include chip detection, DVB-T lock reporting, tuner RF power reads, stream output modes, GPIO operations, and IDAC antenna switching.
