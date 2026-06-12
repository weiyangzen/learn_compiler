# Research: sources/linux/include/uapi/linux/spi/spi.h

## Purpose
`spi.h` defines the SPI mode and capability bit definitions shared by SPI controllers and spidev. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `none declared in this header`; ioctl or command macros `none declared in this header`; and notable constants/attributes `SPI_CPHA, SPI_CPOL, SPI_MODE_0, SPI_MODE_1, SPI_MODE_2, SPI_MODE_3, SPI_MODE_X_MASK, SPI_CS_HIGH, SPI_LSB_FIRST, SPI_3WIRE, SPI_LOOP, SPI_NO_CS, SPI_READY, SPI_TX_DUAL, and 11 more`.
The header exposes 26 preprocessor definitions, 0 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
callers compose SPI_MODE_* values and feature bits for polarity, phase, chip-select behavior, multi-lane transfer widths, 3-wire, loopback, no-CS, ready, and MOSI-idle configuration. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/const.h>. These are the only dependencies visible in the listed source file.

## Integration points
included by spidev.h and SPI-facing userspace tools; linux/const.h supplies _BITUL for stable bit masks. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
mode bits are consumed by many controllers with differing hardware support; userspace should negotiate through driver ioctls instead of assuming every flag is accepted. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/spi/spi.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
