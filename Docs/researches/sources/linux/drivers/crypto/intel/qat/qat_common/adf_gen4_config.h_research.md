# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_config.h

## Purpose
This header declares the generation-4 configuration helpers implemented in `adf_gen4_config.c`.

## Important APIs/Data Structures
- `adf_gen4_dev_config()`
- `adf_gen4_cfg_dev_init()`
- `adf_crypto_dev_config()`
- `adf_comp_dev_config()`
- `adf_no_dev_config()`

## Control Flow
No local logic exists. The header exposes both the public orchestration entrypoints and the lower-level service-specific builders.

## Dependencies
It includes `adf_accel_devices.h` for the device type.

## Integration Points
This file is the contract used by generation-specific setup code to initialize default service policy and populate the config database.

## Risks
Because the service-specific helpers are also declared, external callers could bypass the intended orchestration in `adf_gen4_dev_config()` and create inconsistent config state if they are used out of order.

## Test/Build Signals
The include guard and function list indicate a stable internal interface. Build coverage comes from any code path that configures gen4 devices.
