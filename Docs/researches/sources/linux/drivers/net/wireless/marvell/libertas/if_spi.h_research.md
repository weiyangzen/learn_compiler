# Research: sources/linux/drivers/net/wireless/marvell/libertas/if_spi.h

## Purpose
`if_spi.h` defines the SPI interface unit register map, interrupt bits, firmware-loading constants, buffer sizing, and bus-mode constants for Marvell Libertas SPI devices.

## Important APIs/data structures
The file contains macros rather than C functions. Important constants include `IF_SPI_CMD_BUF_SIZE`, helper/main firmware load sizes and magic values, read/write operation masks, SPU register offsets for I/O, command, and data ports, scratch registers, frame status, host/card interrupt registers, and bus delay modes. Macros decode card ID and revision from `IF_SPI_DEVICEID_CTRL_REG`.

## Control flow
There is no executable flow in the header. `if_spi.c` maps these constants into SPU operations: firmware loading writes chunks through `IF_SPI_CMD_RDWRPORT_REG`, normal RX/TX uses command or data port registers, and interrupt-driven work checks `IF_SPI_HIST_*` status bits before moving packets.

## Dependencies
The constants are tied to the Marvell SPI interface unit hardware contract and are used with Linux SPI transfers. They also reflect firmware bootloader conventions such as `SUCCESSFUL_FW_DOWNLOAD_MAGIC` and `FIRMWARE_DNLD_OK`.

## Integration points
`if_spi.c` is the primary integration point. Firmware setup uses scratch registers and download status bits; runtime packet flow uses `IF_SPI_HIST_CMD_UPLOAD_RDY`, `IF_SPI_HIST_RX_UPLOAD_RDY`, `IF_SPI_HIST_CMD_DOWNLOAD_RDY`, `IF_SPI_HIST_TX_DOWNLOAD_RDY`, and card event bits.

## Risks
Incorrect masks or offsets can break firmware load, interrupt handling, or packet transport. `IF_SPI_CMD_BUF_SIZE` must stay large enough for Libertas command and upload buffers and aligned to avoid overrun after `ALIGN(len, 4)`. Bus mode and delay constants affect hardware timing and should not be changed without device testing.

## Test/build signals
Compile signals come from the SPI transport. Runtime validation is chip revision reads, correct delay register reads, firmware load confirmation, interrupt status processing, and absence of SPI I/O errors or command timeouts.
