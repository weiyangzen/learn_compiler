# Research: sources/linux/tools/testing/selftests/gpio/gpio-chip-info.c

## Purpose
Small GPIO cdev helper that prints chip name, label, or line count.

## Important APIs/Data Structures
Uses `struct gpiochip_info` and `GPIO_GET_CHIPINFO_IOCTL`.

## Control Flow
Parses `<chip path> [name|label|num-lines]`, opens the chip, queries chip info, prints the requested field, and exits.

## Dependencies
Requires Linux GPIO UAPI header and accessible GPIO character device.

## Integration Points
Used by GPIO shell tests to validate configfs/sysfs state through the character-device API.

## Risks
Does not close fd explicitly before exit, which is harmless for this short helper.

## Test/Build Signals
Exit success prints requested value; usage/open/ioctl/unknown command failures exit nonzero.
