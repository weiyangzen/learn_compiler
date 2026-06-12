# Research: sources/linux/drivers/net/can/m_can/tcan4x5x.h

## Purpose
`tcan4x5x.h` is the private header shared by the TCAN4x5x SPI core and regmap implementation. It defines the SPI command/buffer format, private driver state, and the regmap initialization entry point.

## Important APIs/data structures
`struct tcan4x5x_buf_cmd` is a packed SPI command header containing command byte, big-endian 16-bit address, and length. `struct tcan4x5x_map_buf` combines that command with a 256-word data buffer and cacheline alignment. `struct tcan4x5x_priv` embeds `struct m_can_classdev` and stores the regmap, SPI device, reset/wake/state GPIOs, regulator, RX/TX SPI buffers, and `nwkrq_voltage_vio` option. `tcan4x5x_spi_cmd_set_len()` converts byte length to TCAN's u32-count length field. `tcan4x5x_regmap_init()` is declared for the core probe path.

## Control flow
The SPI core allocates a class device sized for `struct tcan4x5x_priv`; both TCAN source files recover private state from either the embedded class device or SPI driver data. The regmap implementation fills `map_buf_tx` and `map_buf_rx` for every SPI transaction using the command format declared here.

## Dependencies
The header depends on GPIO, regmap, regulator, SPI, and `m_can.h`. It assumes TCAN SPI transfers operate on 32-bit register words and that command length is expressed as `len >> 2`.

## Integration points
Included by `tcan4x5x-core.c` for device control and by `tcan4x5x-regmap.c` for SPI framing. It bridges TCAN-specific state to the generic M_CAN class through the embedded `cdev`.

## Risks
The 256-word buffer size constrains regmap raw transfers. Incorrect packing or endian handling in `tcan4x5x_buf_cmd` would corrupt every SPI command. Since the private struct embeds the class device, changes to allocation or `container_of` use must preserve that relationship.

## Test/build signals
Header changes should compile both TCAN source files. Runtime signals include successful regmap initialization, correct ID register reads, and stable bulk MRAM access using the shared buffers.
