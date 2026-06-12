# Research: sources/linux/drivers/fwctl/bnxt/main.c

## Purpose
- Implements a fwctl provider for Broadcom bnxt NIC firmware HWRM commands.
- Allows userspace tools to issue a scoped subset of bnxt firmware RPCs through the common fwctl character-device API.

## Important APIs/Data Structures
- `struct bnxtctl_uctx` extends `struct fwctl_uctx` with per-open capability bits.
- `struct bnxtctl_dev` embeds `struct fwctl_device` and stores `struct bnxt_aux_priv`.
- `bnxtctl_validate_rpc()` whitelists HWRM request types and maps them to fwctl scopes.
- `bnxtctl_fw_rpc()` wraps user input in `struct bnxt_fw_msg`, sends it with `bnxt_send_msg()`, and returns the firmware response buffer.

## Control Flow
- Auxiliary probe allocates a fwctl device under the bnxt PCI device, stores aux state, registers with fwctl, and publishes driver data.
- Opening a context grants inline/query/send capabilities; `FWCTL_INFO` returns those capabilities.
- RPC execution validates request and response sizes, selects a timeout based on request type, locks `edev->en_dev_lock`, enforces the whitelist, then calls bnxt firmware.
- Removal unregisters the fwctl device and drops the core-owned reference.

## Dependencies
- Depends on the auxiliary bus, bnxt ULP interfaces, bnxt HSI request/response structures, and the fwctl core namespace.
- Uses UAPI headers `<uapi/fwctl/fwctl.h>` and `<uapi/fwctl/bnxt.h>`.
- Relies on `BNXT_EN_FLAG_ULP_STOPPED` to reject commands while the base device is unavailable.

## Integration Points
- Binds to auxiliary device name `bnxt_en.fwctl`.
- Integrates vendor-specific HWRM command policy with the generic fwctl scope model.
- Reports device type `FWCTL_DEVICE_TYPE_BNXT` to userspace.

## Risks
- The manual request whitelist is security-critical; omissions break tools, while overly broad entries could expose destructive firmware operations.
- Error responses are intentionally copied back even when `bnxt_send_msg()` fails after firmware processing, so callers must parse both errno and HWRM status.
- Long-running NVM operations use longer timeouts; bad timeout classification can cause false failures.

## Test/Build Signals
- Build success checks bnxt HSI constants, auxiliary bus use, and FWCTL namespace imports.
- Runtime signals include fwctl node creation for bnxt devices, correct `FWCTL_INFO` capability data, allowed query commands succeeding, and disallowed commands returning permission errors.
