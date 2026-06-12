# Research: sources/linux/drivers/vfio/pci/qat/Kconfig

## Purpose
This Kconfig file defines the Intel QAT VFIO PCI live-migration driver option.

## Important APIs/Data Structures
- `config QAT_VFIO_PCI` is a tristate option.
- It selects `VFIO_PCI_CORE`.
- It depends on at least one supported QAT PF driver family: `CRYPTO_DEV_QAT_4XXX`, `CRYPTO_DEV_QAT_420XX`, or `CRYPTO_DEV_QAT_6XXX`.

## Control Flow
Enabling the option lets the QAT VFIO PCI module build and exposes migration support for QAT virtual functions through VFIO.

## Dependencies
The driver requires QAT PF migration services from the crypto QAT driver families and the generic VFIO PCI core.

## Integration Points
The symbol controls the sibling Makefile and ensures the module is only offered when a compatible QAT migration backend can be present.

## Risks
The dependency expression must stay aligned with supported device IDs and the `linux/qat/qat_mig_dev.h` API. If a new QAT generation is added in `main.c`, Kconfig must be updated too.

## Test/Build Signals
Build validation is enabling `CONFIG_QAT_VFIO_PCI` with a supported QAT driver family and confirming `qat_vfio_pci` compiles and imports the `CRYPTO_QAT` namespace.
