# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_fru_eeprom.c

## Purpose
This file reads IPMI FRU product information from server-card EEPROMs and exposes selected fields through sysfs. It identifies supported ASIC/SKU combinations, reads EEPROM data over AMDGPU-managed I2C, validates checksums, parses product fields, and creates product metadata attributes.

## Important APIs and Data Structures
The public APIs are `amdgpu_fru_get_product_info()`, `amdgpu_fru_sysfs_init()`, and `amdgpu_fru_sysfs_fini()`. Internal support detection uses VBIOS part-number substrings, ASIC type, IP versions, SR-IOV/APU filters, and FRU EEPROM base addresses. Parsed values are stored in `struct amdgpu_fru_info`.

## Control Flow
Support detection rejects VFs and APUs, then selects an EEPROM address or unsupported status based on MP1/MP0 generation and known server SKU markings. Product info allocation initializes serial from `adev->unique_id`, verifies the FRU I2C adapter, reads the IPMI common header, checks version and checksum, locates the Product Info Area, reads and validates it, then walks type/length fields for manufacturer, product name, part number, serial, and FRU ID. Sysfs init creates read-only attributes only when FRU support and parsed info exist.

## Dependencies
The file depends on AMDGPU device state, ATOM VBIOS context, IP-version helpers, SR-IOV/APU flags, PM-owned FRU I2C adapter, common EEPROM helpers, Linux sysfs, and PCI-related headers.

## Integration Points
Device initialization calls the product-info reader and later sysfs setup. Attributes appear on the GPU device kobject as `product_name`, `product_number`, `serial_number`, `fru_id`, and `manufacturer`. The EEPROM transfer implementation is in `amdgpu_eeprom.c`.

## Risks
SKU support currently relies on VBIOS string matching, which is brittle for new boards or naming changes. Some supported platforms return `FRU_EEPROM_MADDR_INV`, meaning sysfs may remain absent despite hardware-level support. Parsing assumes IPMI field layout and uses bounded copies, but malformed length fields can truncate data or stop parsing early. Sysfs show functions assume `adev->fru_info` exists.

## Test and Build Signals
Build signals are AMDGPU with I2C and sysfs. Runtime tests need supported server GPUs: dmesg should show no bad-header/checksum errors, sysfs attributes should contain expected FRU values, unsupported APUs/VFs should skip cleanly, and missing I2C access should return warnings without probe failure.
