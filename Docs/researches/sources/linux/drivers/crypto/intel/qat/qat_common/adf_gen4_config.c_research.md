# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_config.c

## Purpose
This file builds the kernel configuration database for generation-4 devices. It supports crypto-only, compression-only, and no-service layouts, and it also seeds the default `ServicesEnabled` policy for a device before full configuration.

## Important APIs/Data Structures
- Service-specific builders: `adf_crypto_dev_config()`, `adf_comp_dev_config()`, `adf_no_dev_config()`.
- Top-level config entrypoint: `adf_gen4_dev_config()`.
- Early default policy helper: `adf_gen4_cfg_dev_init()`.
- External helpers: `adf_cfg_section_add()`, `adf_cfg_add_key_value_param()`, `adf_get_service_enabled()`, and `adf_heartbeat_save_cfg_param()`.

## Control Flow
`adf_gen4_dev_config()` creates `ADF_KERNEL_SEC` and `Accelerator0`, then dispatches by service mode: `SVC_SYM_ASYM` uses the crypto builder, `SVC_DC`/`SVC_DCC` use compression, and everything else writes zero instances. The builders compute instance counts from CPU count and bank count, emit fixed ring assignments and sizes, and finally record `ADF_NUM_CY`/`ADF_NUM_DC`. On success the function sets `ADF_STATUS_CONFIGURED`. `adf_gen4_cfg_dev_init()` separately adds `ADF_GENERAL_SEC`, chooses `ADF_CFG_CY` for even devices and `ADF_CFG_DC` for odd ones, stores that under `ADF_SERVICES_ENABLED`, and saves the minimum heartbeat timer.

## Dependencies
The file depends on config-layer headers, service enumeration from `adf_cfg_services.h`, device helpers in `adf_common_drv.h`, and crypto/compression-facing string constants.

## Integration Points
The emitted config keys are later consumed by ring and service initialization code. `adf_gen4_cfg_dev_init()` is also a policy bridge between device numbering and default enabled service mode, which affects what `adf_get_service_enabled()` returns when `adf_gen4_dev_config()` runs.

## Risks
The ring numbering differs from gen2 and is embedded as constants here, so mismatches with transport expectations would break service traffic. The early even/odd device policy in `adf_gen4_cfg_dev_init()` is simplistic and could surprise callers if platform policy differs. Partial writes before an error are again possible.

## Test/Build Signals
The file exports `adf_gen4_dev_config()` and `adf_gen4_cfg_dev_init()`, showing both are intended for reuse. Runtime signals are successful config insertion, correct service counts, and downstream ring creation matching the bank layout selected here.
