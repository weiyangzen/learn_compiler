# Research: sources/linux/drivers/nfc/st21nfca/Kconfig

## Purpose

This Kconfig fragment defines build-time selection for the STMicroelectronics ST21NFCA HCI-based NFC driver and its I2C transport.

## Important APIs/Data Structures

- `config NFC_ST21NFCA` is the hidden shared HCI core option and selects `CRC_CCITT`.
- `config NFC_ST21NFCA_I2C` is the user-visible I2C transport option.
- The I2C option depends on `NFC_HCI`, `I2C`, and `NFC_SHDLC`, and selects the shared core.

## Control Flow

There is no runtime flow. Kconfig selection determines whether the shared HCI core and I2C transport are included by kbuild.

## Dependencies

The fragment depends on NFC HCI support, I2C support, SHDLC support, and CRC-CCITT support for the transport framing.

## Integration Points

The hidden core maps to `st21nfca_hci`, while the I2C option maps to `st21nfca_i2c`. The selected dependencies correspond to the code's use of NFC HCI/LLC APIs and CRC computation in the I2C framing layer.

## Risks

The hidden core relies on the transport option to select it, so any future transport must do the same. `CRC_CCITT` is selected by the core even though CRC use is in I2C framing; changing transport composition should keep that dependency reachable.

## Test/Build Signals

Configuration tests should verify that `NFC_ST21NFCA_I2C=m` builds both `st21nfca_hci.ko` and `st21nfca_i2c.ko`. The option should be unavailable without NFC HCI, I2C, or NFC SHDLC support.
