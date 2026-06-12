# Research: sources/linux/drivers/net/ethernet/qualcomm/qca_7k.h

## Purpose
This header defines QCA7K SPI command bits, internal register offsets, buffer sizes, interrupt bits, and prototypes for low-level SPI register helpers.

## Important APIs/Data Structures
- Command bits include `QCA7K_SPI_READ`, `QCA7K_SPI_WRITE`, `QCA7K_SPI_INTERNAL`, and `QCA7K_SPI_EXTERNAL`.
- Size constants include `QCASPI_CMD_LEN`, `QCASPI_HW_PKT_LEN`, and `QCASPI_HW_BUF_LEN`.
- Register macros cover buffer size, write-space, read-available, SPI config/status, interrupt cause/enable, watermarks, signature, and action control.
- Interrupt bit macros include packet-available, read/write buffer errors, address error, CPU-on, and write-buffer-watermark events.
- Prototypes expose `qcaspi_spi_error()`, `qcaspi_read_register()`, and `qcaspi_write_register()`.

## Control Flow
The header has no executable flow. It supplies constants consumed by the register-access and SPI netdev implementation.

## Dependencies
It includes Linux types and `qca_spi.h` for `struct qcaspi` references in prototypes.

## Integration Points
`qca_7k.c`, `qca_spi.c`, and `qca_debug.c` include this header to issue commands, interpret interrupts, check signatures, and size device buffers.

## Risks
Register and bit definitions must match QCA7000 hardware. `QCASPI_HW_BUF_LEN` is used to validate device-reported buffer availability; wrong values could drop valid traffic or overrun hardware. The include relationship with `qca_spi.h` means this header is tied to the SPI transport, not just generic QCA7K registers.

## Test/Build Signals
Compile-time signal is successful build of QCA SPI and debug code. Runtime validation includes correct interrupt decoding, signature value `QCASPI_GOOD_SIGNATURE`, and valid buffer availability checks during TX/RX.
