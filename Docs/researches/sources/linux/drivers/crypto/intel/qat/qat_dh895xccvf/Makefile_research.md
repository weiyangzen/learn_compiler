# Research: sources/linux/drivers/crypto/intel/qat/qat_dh895xccvf/Makefile

## Purpose
This kbuild file assembles the DH895xCC virtual-function QAT driver object.

## Important APIs / Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_QAT_DH895xCCVF) += qat_dh895xccvf.o` gates VF driver build.
- `qat_dh895xccvf-y := adf_drv.o adf_dh895xccvf_hw_data.o` defines the linked object members.

## Control Flow
When the VF config symbol is enabled, kbuild links the VF PCI driver and VF hardware-data description into `qat_dh895xccvf.o`.

## Dependencies
- Linux kbuild and the VF config symbol.

## Integration Points
- Ties the VF PCI entry points to the hardware-data initializer used by the generic QAT core.

## Risks
- Missing either object would produce an incomplete VF driver.

## Test / Build Signals
- Build presence of `qat_dh895xccvf.o` is the primary signal.
- Link errors usually indicate symbol mismatches between the VF probe code and VF hardware-data callbacks.
