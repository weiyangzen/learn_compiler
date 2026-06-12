# Research: sources/linux/drivers/media/usb/dvb-usb-v2/rtl28xxu.h

## Purpose
This header defines the Realtek RTL28xxU bridge state, USB command constants, tuner/chip enumerations, request structures, and a large register map used by `rtl28xxu.c`.

## Important APIs/Data Structures
`struct rtl28xxu_dev` stores buffers, chip/tuner identity, tuner name, demod page cache, I2C client pointers, slave-demod selection, SDR platform device, and platform-data union. `enum rtl28xxu_chip_id` and `enum rtl28xxu_tuner` identify hardware. `struct rtl28xxu_req`, `rtl28xxu_reg_val`, and `rtl28xxu_reg_val_mask` describe USB/register operations. Macros define command indexes and USB/SYS/IR register addresses.

## Control Flow
No runtime flow is in this header. The command and register constants control branch decisions in the implementation, especially command index selection, power control, I2C transfer routing, and RC setup.

## Dependencies
It includes Linux platform-device support, `dvb_usb.h`, RTL demod headers, slave demod headers, and tuner headers. The included headers supply platform data structures used in the state union and attach paths.

## Integration Points
`rtl28xxu.c` consumes this header for all bridge protocol definitions. Demod, tuner, SDR, and RC integration relies on the shared enums and register map.

## Risks
The tuner enum is explicitly documented as a hack that must stay synchronized with the RTL2832 demod driver. Register constants span multiple address spaces, so the implementation must choose correct USB command indexes based on register ranges.

## Test/Build Signals
Build validates that all included frontend/tuner headers and platform-data names are available. Runtime validation is indirect through successful chip/tuner detection, I2C access, RC register programming, power control, and stream endpoint setup.
