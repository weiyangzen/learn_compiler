# Research: sources/linux/include/linux/platform_data/cros_ec_chardev.h

## Purpose
Defines the ChromeOS EC character-device userspace ABI version, memory-read structure, and ioctl numbers.

## Important APIs/Data Structures
`CROS_EC_DEV_VERSION` is `"1.0.0"`. `struct cros_ec_readmem` carries EC memory-map offset, byte count, and an `EC_MEMMAP_SIZE` buffer. Ioctls include `CROS_EC_DEV_IOCXCMD` for EC commands, `CROS_EC_DEV_IOCRDMEM` for mapped memory reads, and `CROS_EC_DEV_IOCEVENTMASK` for event-mask handling.

## Control Flow
Userspace opens the character device and issues ioctl calls. Command ioctls pass `struct cros_ec_command`; readmem ioctls fill `buffer` and return bytes read or a negative error.

## Dependencies
Includes `linux/bits.h`, `linux/ioctl.h`, `linux/types.h`, and `linux/platform_data/cros_ec_commands.h`.

## Integration Points
Integrates the EC character device with userspace tools and the ChromeOS EC command/memory-map ABI.

## Risks
This is a userspace ABI, so struct layout and ioctl numbers are stable contracts. `bytes == 0` has special string-read meaning, and reads must not exceed `EC_MEMMAP_SIZE`.

## Test/Build Signals
Build ChromeOS EC chardev and userspace headers. Runtime checks should issue command, memory-read, and event-mask ioctls and verify bounds/error handling.
