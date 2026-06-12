# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/qtn_hw_ids.h

## Purpose
`qtn_hw_ids.h` centralizes Quantenna PCI vendor/device IDs, chip ID masks, firmware image names, and a small helper for reading chip identity from memory-mapped device registers.

## Important APIs/data structures
- PCI constants: `PCIE_VENDOR_ID_QUANTENNA` and `PCIE_DEVICE_ID_QSR`.
- Register and mask constants: `QTN_REG_SYS_CTRL_CSR`, `QTN_CHIP_ID_MASK`, `QTN_CHIP_ID_TOPAZ`, `QTN_CHIP_ID_PEARL`, `QTN_CHIP_ID_PEARL_B`, and `QTN_CHIP_ID_PEARL_C`.
- Firmware names: `QTN_PCI_PEARL_FW_NAME`, `QTN_PCI_TOPAZ_FW_NAME`, and `QTN_PCI_TOPAZ_BOOTLD_NAME`.
- `qtnf_chip_id_get()` reads `QTN_REG_SYS_CTRL_CSR` via `readl()` and masks out the chip ID bits.

## Control flow
The only executable path is `qtnf_chip_id_get()`: it reads a 32-bit MMIO board-revision/control register from `regs_base + QTN_REG_SYS_CTRL_CSR` and returns the bits selected by `QTN_CHIP_ID_MASK`.

## Dependencies
The header includes `<linux/pci_ids.h>` and uses kernel MMIO annotations/types through surrounding include context. The helper depends on a valid `void __iomem *regs_base` mapping and on the device register layout matching the documented offset and mask.

## Integration points
- PCI probe and firmware-loading code use the vendor/device IDs and firmware name constants to select hardware-specific boot paths.
- `util.c` uses the chip ID constants in `qtnf_chipid_to_string()`.
- PCIe platform code can call `qtnf_chip_id_get()` after mapping device registers.

## Risks
- Incorrect chip ID masks or firmware names cause wrong image selection or unsupported-hardware handling.
- `qtnf_chip_id_get()` has no null or mapping validation; callers must only pass live MMIO mappings.
- New chip revisions need both constants here and string/firmware handling elsewhere.

## Test/build signals
- Build coverage verifies the constants compile wherever qtnfmac PCI code includes this header.
- Runtime signals include correct chip string logging, successful firmware request for the selected image, and correct behavior across Topaz/Pearl revisions.
- Hardware bring-up should check that `readl()` returns expected chip ID bits before firmware selection.
