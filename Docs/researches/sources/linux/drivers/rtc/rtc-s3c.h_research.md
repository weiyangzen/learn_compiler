# Research: sources/linux/drivers/rtc/rtc-s3c.h

## Purpose
This header defines the register offsets and bit masks for the Samsung S3C2410-family RTC hardware block used by `rtc-s3c.c`. It is a narrow hardware contract rather than an executable driver.

## Important APIs and Data Structures
The header does not define functions or C structs. It provides `S3C2410_RTCREG(x)` plus register offsets for interrupt pending, control, alarm control, alarm fields, and current time fields. Important masks include alarm and tick interrupt pending bits, RTC enable/control bits, alarm field enable bits, and S3C64xx tick enable.

## Control Flow
There is no runtime control flow in this header. Its constants are consumed by the C driver to perform MMIO reads/writes for time, alarm setup, interrupt acknowledgement, and controller enable/disable.

## Dependencies
The header is self-contained apart from the C preprocessor. It uses a traditional include guard and assumes the including source provides MMIO accessors and type context.

## Integration Points
`rtc-s3c.c` includes this header and uses the offsets against its mapped RTC base address. The alarm enable masks directly determine which alarm fields are meaningful to the RTC core.

## Risks
Any incorrect offset or mask affects hardware register access globally for the S3C RTC driver. The header names are S3C2410-centric while the C driver also supports later compatible blocks, so shared constants must match all supported hardware or be variant-gated in the C file.

## Test and Build Signals
Build signal is successful inclusion by `rtc-s3c.c` without duplicate definitions or missing masks. Runtime validation is indirect: correct time register reads/writes, alarm field enables, and interrupt acknowledgement in the S3C driver confirm that these definitions match hardware.
