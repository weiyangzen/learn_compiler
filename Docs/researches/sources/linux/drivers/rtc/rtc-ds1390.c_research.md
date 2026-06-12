# Research: sources/linux/drivers/rtc/rtc-ds1390.c

## Purpose
`rtc-ds1390.c` provides minimal SPI RTC support for Dallas/Maxim DS1390/DS1393/DS1394-family chips. It implements time read/write and optional device-tree trickle charger setup, while leaving alarm and other chip features unsupported.

## Important APIs/Data Structures
`struct ds1390` stores the RTC device and a 9-byte command/data buffer. `ds1390_set_reg()` and `ds1390_get_reg()` implement single-register SPI access using the high address bit as write indicator. `ds1390_rtc_ops` contains `read_time` and `set_time`.

## Control Flow
Probe forces SPI mode 3 and 8-bit words, allocates state, verifies the seconds register can be read, applies optional OF trickle charger configuration, and registers the RTC. Time reads issue a burst-like transfer starting at seconds and decode seven BCD fields, using the month century bit to add 100 years. Time writes send seconds through year with the write bit set, encode BCD fields, and set the month century bit for years after 1999.

## Dependencies
The driver depends on SPI, RTC class registration, BCD helpers, OF properties, and SPI/OF device id tables.

## Integration Points
It binds SPI id `ds1390`, alias `spi:rtc-ds1390`, and OF compatible `dallas,ds1390`. Device-tree properties `trickle-resistor-ohms` and `trickle-diode-disable` configure the charger register.

## Risks
`ds1390_set_reg()` ignores `spi_write()` errors, including trickle charger writes. Probe ignores `spi_setup()` return status. The driver does not support hardware alarms despite defining alarm register constants. Weekday is decoded directly from BCD without converting from the Linux zero-based convention. Trickle charger settings are electrical and only warn for unsupported resistor values.

## Test/Build Signals
Build requires SPI, OF, BCD, and RTC support. Runtime validation should cover SPI mode setup, seconds-register probe read, time set/read round trips with century bit behavior, optional trickle charger programming, and absence of advertised alarm functionality.
