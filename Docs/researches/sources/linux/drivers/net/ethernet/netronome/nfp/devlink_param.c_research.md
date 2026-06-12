# Research: sources/linux/drivers/net/ethernet/netronome/nfp/devlink_param.c

## Purpose
`devlink_param.c` exposes selected persistent NFP firmware/driver policy knobs through generic devlink parameters. It maps devlink u8 enum values to NSP HWinfo keys for firmware load policy and reset-on-driver-probe behavior.

## Important APIs/data structures
`struct nfp_devlink_param_u8_arg` describes each supported parameter: HWinfo key name, default HWinfo value, invalid/unknown devlink value, HWinfo-to-devlink mapping, devlink-to-HWinfo mapping, and validation maxima.

`nfp_devlink_u8_args[]` defines mappings for `DEVLINK_PARAM_GENERIC_ID_FW_LOAD_POLICY` via `app_fw_from_flash` and `DEVLINK_PARAM_GENERIC_ID_RESET_DEV_ON_DRV_PROBE` via `abi_drv_reset`.

The devlink callbacks are `nfp_devlink_param_u8_get()`, `nfp_devlink_param_u8_set()`, and `nfp_devlink_param_u8_validate()`. Registration helpers are `nfp_devlink_params_register()` and `nfp_devlink_params_unregister()`.

## Control flow
Registration first calls `nfp_devlink_supports_params()`, which opens the NSP and requires both HWinfo lookup and set support. If unsupported, registration returns zero or the NSP error without registering parameters.

Get opens NSP, looks up the HWinfo key with a default fallback, parses the string value as a long, validates it against the supported HWinfo range, and maps it to `ctx->val.vu8`. Invalid HWinfo values either map to a generic unknown devlink value or propagate a configured negative error.

Set opens NSP, formats `key=value` using the devlink-to-HWinfo mapping, and calls `nfp_nsp_hwinfo_set()`. Validation rejects out-of-range devlink values and rejects the unknown/invalid sentinel as a requested value.

## Dependencies
This file depends on devlink parameter APIs, NFP PF/devlink private data, NSP accessors, and NSP constants for app firmware load and driver reset policy values.

## Integration points
The PF devlink setup calls `nfp_devlink_params_register()` after devlink creation and unregisters through `nfp_devlink_params_unregister()`. Values are persisted in HWinfo through NSP rather than held in driver-local state.

## Risks
The array is indexed by generic devlink parameter IDs, so unsupported IDs must remain guarded by the `id >= ARRAY_SIZE()` checks. HWinfo parsing uses a fixed 32-byte buffer and string formatting; new keys or values must fit. Unregister repeats the NSP support probe, so if NSP availability changes between register and unregister, cleanup may skip unregistering previously registered params.

## Test/build signals
Build signals come from devlink and NSP API availability. Runtime tests should verify param registration only when NSP lookup/set are supported, get returns defaults when HWinfo is absent, invalid HWinfo maps to unknown, set persists the mapped HWinfo value, and validation rejects unknown or out-of-range values.
