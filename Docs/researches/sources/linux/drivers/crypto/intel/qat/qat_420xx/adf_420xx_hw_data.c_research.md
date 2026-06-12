# Research: sources/linux/drivers/crypto/intel/qat/qat_420xx/adf_420xx_hw_data.c

## Purpose
This file is the hardware-description layer for Intel QAT 420xx devices. It translates PCI fuse state, enabled service mode, firmware layout, rate-limiting constants, and generation-specific callbacks into a fully initialized `struct adf_hw_device_data`.

## Important APIs/Data Structures
- Firmware/object placement is described by `adf_420xx_fw_objs[]` and several `struct adf_fw_config` arrays for service mixes like `SVC_SYM_ASYM`, `SVC_DC`, and `SVC_DCC`.
- `adf_420xx_class` names the device class and tracks instances.
- Helper functions such as `get_ae_mask()`, `get_accel_cap()`, `uof_get_num_objs()`, `uof_get_name_420xx()`, `get_rp_group()`, and `get_ena_thd_mask()` adapt hardware/service state into the generic ADF interface.
- `adf_init_hw_data_420xx()` is the main exported initializer; `adf_clean_hw_data_420xx()` reverses the class-instance count.

## Control Flow
- `get_ae_mask()` starts from the full AE mask and removes groups disabled by fuse bits in `ADF_FUSECTL4`.
- Service-selection helpers choose the correct firmware object table based on `adf_get_service_enabled(accel_dev)`.
- `update_ae_mask()` intersects the fuse-derived mask with the AEs actually needed for the selected firmware objects, ensuring capability reporting matches configured services.
- `get_accel_cap()` reads fuse bits from PCI config space, derives symmetric/asymmetric/compression capability masks, and returns the subset appropriate to the active service configuration.
- `adf_init_hw_data_420xx()` fills dozens of function pointers and constants in `struct adf_hw_device_data`, mostly by wiring this family into generic Gen4 helpers.

## Dependencies
- Relies heavily on the QAT ADF common layer: admin comms, arbiter setup, PF/VF ops, PM, RAS, TL, VF migration, timers, and Gen4 CSR helpers.
- Reads PCI config space and uses service IDs from the broader QAT framework.
- Includes the local family header `adf_420xx_hw_data.h` and `icp_qat_hw.h`.

## Integration Points
- This file is consumed by the generic `qat_420xx` driver to specialize it for real 420xx hardware.
- Firmware naming here (`qat_420xx*.bin`) must align with deployed firmware blobs and loader expectations.
- Capability and AE-mask logic directly shape what services the upper QAT stack advertises to user space and kernel consumers.

## Risks
- Capability masking is fuse- and service-sensitive; incorrect masking can advertise unsupported crypto/compression features or hide working ones.
- The initializer sets a large function-pointer table. Missing or mismatched assignments can break probe, reset, PM, or admin control paths far from this file.
- `get_rp_group()` and thread-mask logic encode service-placement policy; mistakes can degrade performance or break firmware scheduling.

## Test/Build Signals
- Built when `CONFIG_CRYPTO_DEV_QAT_420XX` is enabled and linked into the family driver.
- Runtime signals include correct firmware object selection for each service mode, accurate capability exposure after probing fused SKUs, and valid ring/service mappings.
- Regression coverage should vary service modes (`SYM`, `ASYM`, `DC`, mixed modes) and fuse configurations, then verify the resulting `ae_mask`, capabilities, and firmware-object selection.
