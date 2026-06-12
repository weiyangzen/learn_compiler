# Research: sources/linux/drivers/nfc/nxp-nci/Kconfig

## Purpose
Defines the kernel configuration switches for the NXP NCI NFC driver family. It separates the generic NXP NCI core from its I2C transport module.

## Important APIs/data structures
The file declares `CONFIG_NFC_NXP_NCI` as a tristate generic driver depending on `NFC_NCI`, and `CONFIG_NFC_NXP_NCI_I2C` as a tristate I2C support option depending on `NFC_NXP_NCI && I2C`.

## Control flow
There is no runtime control flow. Build selection flows from enabling the core option, then optionally enabling I2C support for platforms using the I2C bus.

## Dependencies
The core requires the NFC NCI kernel layer. The I2C transport requires the core and I2C subsystem.

## Integration points
The options are consumed by `nxp-nci/Makefile` to build `nxp-nci.o` and `nxp-nci_i2c.o`. Help text identifies supported chip families such as NPC100/PN547, NPC300/PN548, and PN7150.

## Risks
Selecting only the core without a transport yields no physical device support. The help text warns that this kernel NCI driver does not work with NXP libnfc, which is an integration constraint for user-space stacks.

## Test/build signals
Expected module names are `nxp_nci` for the core and `nxp_nci_i2c` for I2C when built as modules. Build validation should confirm dependencies pull in NFC NCI and I2C as required.
