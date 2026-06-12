# Research: sources/linux/drivers/net/dsa/vitesse-vsc73xx-spi.c

## Purpose

This file is the SPI bus frontend for the shared VSC73xx DSA core. It formats SPI command/address bytes, serializes SPI transfers with a mutex, reads and writes 32-bit big-endian register values, configures the SPI device mode, and delegates all switch logic to the common VSC73xx core.

## Important APIs/Data Structures

- `struct vsc73xx_spi` stores the SPI device, an SPI traffic mutex, and embedded `struct vsc73xx` core state.
- `vsc73xx_make_addr()` encodes SPI read/write mode, block, and subblock into the command byte.
- `vsc73xx_spi_read()` sends a four-byte read command and receives a four-byte register value.
- `vsc73xx_spi_write()` sends a two-byte write command followed by a four-byte register value.
- `vsc73xx_spi_probe()`, `vsc73xx_spi_remove()`, and `vsc73xx_spi_shutdown()` implement the SPI driver lifecycle.
- `vsc73xx_spi_ops` bridges the core's read/write abstraction to SPI transfers.
- OF and SPI ID tables match VSC7385, VSC7388, VSC7395, and VSC7398.

## Control Flow

- Probe allocates `struct vsc73xx_spi`, stores it as driver data, takes a reference to the SPI device, fills the embedded core fields, initializes the mutex, forces SPI mode 0 with 8-bit words, runs `spi_setup()`, then calls `vsc73xx_probe()`.
- Core register access calls `vsc73xx_spi_read()` or `vsc73xx_spi_write()`. Each validates the block/subblock, constructs transfers, locks the SPI mutex around `spi_sync()`, and converts the 32-bit value manually.
- Remove calls the core remove helper if driver data is present.
- Shutdown calls the core shutdown helper and clears SPI driver data.

## Dependencies

- Depends on Linux SPI, OF, module, mutex, and kernel APIs.
- Depends on `vitesse-vsc73xx.h` for shared core structs and exported lifecycle/address-validation helpers.
- Shares all higher-level switch behavior with `vitesse-vsc73xx-core.c`.

## Integration Points

- Device tree or SPI device IDs bind this frontend to the hardware transport.
- The common core uses `vsc73xx_spi_ops` without knowing the switch is attached over SPI.
- SPI transfer serialization protects multi-transfer read/write command sequences from concurrent callers.

## Risks

- SPI command formatting differs from platform addressing; incorrect mode/block/subblock encoding breaks all register access.
- Register values are assembled/disassembled manually in big-endian order, so byte order regressions are easy to introduce.
- `spi_dev_get()` is used in probe without an explicit put in remove in this file; lifetime assumptions rely on driver/device management around the SPI device.
- All switch initialization depends on SPI setup succeeding with mode 0 and 8-bit words.

## Test/Build Signals

- Build signal: module must link against shared VSC73xx core exports and SPI driver APIs.
- Probe signal: `spi_setup()` should succeed before core detection reads mailbox and CHIPID registers.
- I/O signal: read/write callbacks should return `-EINVAL` for invalid block/subblock pairs and sane values for valid core accesses.
- Runtime signal: DSA registration and GPIO registration happen through core after successful SPI probe.

