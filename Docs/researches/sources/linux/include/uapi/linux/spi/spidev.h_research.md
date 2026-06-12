# Research: sources/linux/include/uapi/linux/spi/spidev.h

## Purpose
`spidev.h` defines the spidev character-device ioctl ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `spi_ioc_transfer`; ioctl or command macros `SPI_IOC_MAGIC, SPI_IOC_MESSAGE, SPI_IOC_RD_MODE, SPI_IOC_WR_MODE, SPI_IOC_RD_LSB_FIRST, SPI_IOC_WR_LSB_FIRST, SPI_IOC_RD_BITS_PER_WORD, SPI_IOC_WR_BITS_PER_WORD, SPI_IOC_RD_MAX_SPEED_HZ, SPI_IOC_WR_MAX_SPEED_HZ, and 2 more`; and notable constants/attributes `SPI_IOC_MAGIC, SPI_MSGSIZE, SPI_IOC_MESSAGE, SPI_IOC_RD_MODE, SPI_IOC_WR_MODE, SPI_IOC_RD_LSB_FIRST, SPI_IOC_WR_LSB_FIRST, SPI_IOC_RD_BITS_PER_WORD, SPI_IOC_WR_BITS_PER_WORD, SPI_IOC_RD_MAX_SPEED_HZ, SPI_IOC_WR_MAX_SPEED_HZ, SPI_IOC_RD_MODE32, SPI_IOC_WR_MODE32`.
The header exposes 14 preprocessor definitions, 1 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
user space fills spi_ioc_transfer entries, then passes SPI_IOC_MESSAGE(N) to perform full-duplex or half-duplex transfers; separate ioctls read/write mode, bit order, bits-per-word, speed, and 32-bit mode flags. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>, <linux/ioctl.h>, <linux/spi/spi.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/types.h, linux/ioctl.h, and linux/spi/spi.h; integrates with /dev/spidev* nodes created by SPI device binding. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
tx_buf/rx_buf are user pointers stored as __u64 for 32/64-bit compat; transfer arrays are bounded by SPI_MSGSIZE to keep ioctl payload sizes valid. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/spi/spidev.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
