# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_fru_eeprom.h

## Purpose
This header defines AMDGPU's FRU product-info storage and declares the FRU EEPROM/sysfs lifecycle functions. It is the contract between device initialization code and the FRU parser.

## Important APIs and Data Structures
`struct amdgpu_fru_info` stores `product_number`, `product_name`, `serial`, `manufacturer_name`, and `fru_id` with fixed-size buffers. `AMDGPU_PRODUCT_NAME_LEN` sets the product-name capacity. The declared APIs are `amdgpu_fru_get_product_info()`, `amdgpu_fru_sysfs_init()`, and `amdgpu_fru_sysfs_fini()`.

## Control Flow
The header has no executable logic. Callers allocate/populate `adev->fru_info` through `amdgpu_fru_get_product_info()`, publish attributes with `amdgpu_fru_sysfs_init()`, and remove them with `amdgpu_fru_sysfs_fini()`.

## Dependencies
The declarations require `struct amdgpu_device` from including contexts. The implementation depends on EEPROM, I2C, VBIOS, and sysfs infrastructure, but those dependencies are hidden from the header.

## Integration Points
The data structure is stored from `struct amdgpu_device` as `adev->fru_info`. Sysfs attribute show functions read these fields directly. The header is included by the FRU implementation and AMDGPU initialization/teardown paths.

## Risks
Fixed-length buffers define truncation behavior and must match sysfs expectations. Adding fields requires parser, sysfs, and structure-lifetime updates. The header does not encode whether data is present, so callers must check `adev->fru_info`.

## Test and Build Signals
Compilation of device initialization and FRU parser validates declarations. Runtime validation is visible through stable sysfs FRU fields on supported server boards and clean no-op behavior on unsupported devices.
