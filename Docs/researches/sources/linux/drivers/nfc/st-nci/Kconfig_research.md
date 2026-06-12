# Research: sources/linux/drivers/nfc/st-nci/Kconfig

## Purpose

This Kconfig fragment defines build selection for STMicroelectronics NCI-based NFC controllers and their I2C/SPI transports.

## Important APIs/Data Structures

- `config NFC_ST_NCI` is the hidden shared NCI core selected by bus transports.
- `config NFC_ST_NCI_I2C` exposes the I2C transport and depends on `NFC_NCI && I2C`.
- `config NFC_ST_NCI_SPI` exposes the SPI transport and depends on `NFC_NCI && SPI`.
- Both transport options select the shared `NFC_ST_NCI` core.

## Control Flow

There is no runtime flow. Configuration selection determines whether kbuild includes the shared ST-NCI object and one or more physical transport modules.

## Dependencies

The fragment depends on the Kconfig symbols for NFC NCI, I2C, and SPI support. It is expected to be included by the parent NFC drivers Kconfig.

## Integration Points

The hidden core corresponds to the composite object containing NDLC, NCI core logic, secure-element support, and vendor commands. The I2C and SPI selections map to bus drivers that call the shared NDLC/core probe path.

## Risks

The hidden core has no explicit `depends on NFC_NCI`, so correctness relies on transport options selecting it only when NCI is available. A new transport must select the core or the shared symbols will not be built. Help text names use `st-nci_i2c` and `st-nci_spi`, which should remain aligned with module object names.

## Test/Build Signals

Build configuration tests should verify `NFC_ST_NCI_I2C=m` builds both `st-nci.ko` and `st-nci_i2c.ko`, while `NFC_ST_NCI_SPI=m` builds `st-nci.ko` and `st-nci_spi.ko`. The options should be unavailable when their bus or `NFC_NCI` dependencies are disabled.
