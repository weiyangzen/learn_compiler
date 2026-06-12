# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_common.h

## Purpose
Common include header for CXD2880 driver code, collecting basic Linux helpers and declaring shared utility functions.

## Important APIs/Data Structures
Declares `cxd2880_convert2s_complement()`. It includes Linux types, errno values, delays, bit helpers, and string helpers so lower driver files have a consistent baseline.

## Control Flow
No runtime flow is defined here. Translation units include it before declaring protocol, tuning, or monitor code that uses `u8/u32`, `-EINVAL`, `usleep_range()`, `GENMASK()`, or `memset()/memcpy()`.

## Dependencies
Depends on standard Linux kernel headers: `<linux/types.h>`, `<linux/errno.h>`, `<linux/delay.h>`, `<linux/bits.h>`, and `<linux/string.h>`.

## Integration Points
The header is foundational for almost every CXD2880 component: SPI, register I/O, tuner-demod control, and DVB monitor calculations.

## Risks
Because it is widely included, changing dependencies or helper prototypes can produce broad compile fallout. The conversion helper's signature is part of the internal driver API.

## Test/Build Signals
Successful compilation of all CXD2880 objects verifies include ordering and helper declaration availability. Monitor code exercising signed register conversion is the main runtime signal.
