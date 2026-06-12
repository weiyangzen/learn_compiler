# Research: sources/linux/drivers/char/tpm/st33zp24/Kconfig
## Purpose
This Kconfig file defines the configuration symbols for the STMicroelectronics ST33ZP24 TPM 1.2 driver family. It separates the shared ST33ZP24 core from its I2C and SPI transport frontends.

## Important APIs/Data Structures
- `config TCG_TIS_ST33ZP24` declares the shared core symbol.
- `config TCG_TIS_ST33ZP24_I2C` and `config TCG_TIS_ST33ZP24_SPI` expose the user-visible bus drivers.
- Both transport configs `select TCG_TIS_ST33ZP24`, ensuring the common core is built when either frontend is enabled.

## Control Flow
Users never directly interact with the hidden core symbol in normal configuration flow; selecting either the I2C or SPI transport automatically enables the core. Kbuild then uses these symbols to compile the shared `tpm_st33zp24` object and the chosen bus wrapper module.

## Dependencies
- Depends on Kconfig infrastructure and on the parent TPM Kconfig sourcing this file.
- I2C and SPI variants depend on `I2C` and `SPI` respectively.

## Integration Points
- Consumed by `st33zp24/Makefile`, which maps the three symbols to object files.
- The help text aligns with the code split in `i2c.c`, `spi.c`, and `st33zp24.c`.
- The parent TPM Makefile pulls the entire subdirectory through `CONFIG_TCG_TIS_ST33ZP24`.

## Risks
- Because the core symbol is tristate but not user-facing, misconfigured transport symbols can leave the core compiled without an active frontend or vice versa if Makefile wiring drifts.
- The help text describes TPM 1.2 only; if the runtime core evolves, config descriptions must stay synchronized.

## Test/Build Signals
- Build success requires correct parent Kconfig sourcing and matching Makefile rules.
- `allmodconfig`-style builds are useful because they exercise the hidden core plus both transport wrappers.
