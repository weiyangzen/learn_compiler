# Research: sources/linux/drivers/crypto/intel/qat/qat_dh895xcc/Makefile

## Purpose
This kbuild file assembles the physical-function driver object for the DH895xCC QAT device.

## Important APIs / Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_QAT_DH895xCC) += qat_dh895xcc.o` conditionally enables the module/object.
- `qat_dh895xcc-y := adf_drv.o adf_dh895xcc_hw_data.o` defines the object composition.

## Control Flow
During kbuild evaluation, enabling `CONFIG_CRYPTO_DEV_QAT_DH895xCC` causes the linker to build `qat_dh895xcc.o` from the PCI driver file and the hardware-description file.

## Dependencies
- Linux kbuild.
- The config symbol defined elsewhere in the QAT driver Kconfig.

## Integration Points
- Connects the PF PCI probe/remove implementation with its device-specific hardware-data initializer.

## Risks
- Object list drift would omit critical probe or hardware-data code from the PF driver.

## Test / Build Signals
- The decisive signal is whether `qat_dh895xcc.o` appears in the build when the config symbol is enabled.
- Link failures here usually indicate missing symbols between `adf_drv.o` and `adf_dh895xcc_hw_data.o`.
