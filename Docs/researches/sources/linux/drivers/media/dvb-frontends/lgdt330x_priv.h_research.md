# Research: sources/linux/drivers/media/dvb-frontends/lgdt330x_priv.h

## Purpose
Defines internal LGDT3302/LGDT3303 register address names used by `lgdt330x.c`.

## Important APIs and Data Structures
The central item is `enum I2C_REG`, mapping symbolic names such as `TOP_CONTROL`, `IRQ_STATUS`, AGC registers, carrier/timing registers, LGDT3302/LGDT3303 SNR registers, and packet error counters to byte register addresses.

## Control Flow
The header is declarative. Its values are consumed by read/write helper calls in the C driver, so effective control flow comes from the caller selecting which symbolic register to access for init, tuning, status, and statistics.

## Dependencies
No external headers are included. It depends on the C driver including it in a context where enum values are sufficient for I2C register operations.

## Integration Points
Used only by the LGDT330x implementation to keep register accesses readable and to separate LGDT3302-specific and LGDT3303-specific packet/SNR offsets.

## Risks
Any incorrect enum value directly changes hardware programming or status interpretation. Because the names are shared by multiple code paths, a single register-map error can affect tune setup, lock detection, and DVB statistics.

## Test and Build Signals
Build signal is successful compilation of `lgdt330x.c`. Runtime validation requires known-good register reads for AGC, carrier, SNR, and packet error counters on both LGDT3302 and LGDT3303 hardware.
