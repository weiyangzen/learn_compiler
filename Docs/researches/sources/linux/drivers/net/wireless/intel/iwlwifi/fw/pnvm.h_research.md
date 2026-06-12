# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/pnvm.h

## Purpose
`pnvm.h` declares the PNVM load interface and the helper that derives the filesystem `.pnvm` filename for a transport.

## Important APIs/data structures
- `MVM_UCODE_PNVM_TIMEOUT` defines the PNVM init notification wait as `HZ / 4`.
- `MAX_PNVM_NAME` bounds generated PNVM filenames.
- `iwl_pnvm_load()` loads PNVM/reduced-power data and waits for firmware completion.
- `iwl_pnvm_get_fs_name()` appends `.pnvm` to the firmware-name prefix returned by `iwl_drv_get_fwname_pre()`.

## Control flow
The inline filename helper builds a temporary firmware prefix buffer, calls the shared driver firmware-name helper, and writes `<prefix>.pnvm` into the caller-provided buffer with `snprintf()`.

## Dependencies
- Includes driver, notification wait, and firmware image headers.
- Depends on `FW_NAME_PRE_BUFSIZE` and `iwl_drv_get_fwname_pre()` from driver firmware-loading code.

## Integration points
- Implemented by `pnvm.c`.
- Used by `dump.c` for user-facing missing-PNVM diagnostics.
- Firmware startup uses `iwl_pnvm_load()` with SKU IDs and runtime notification wait data.

## Risks
- Filename truncation is bounded by `max_len`; callers should provide at least `MAX_PNVM_NAME`.
- Timeout tuning affects firmware startup latency and false timeout risk.
- The helper assumes PNVM filenames track the normal firmware prefix exactly.

## Test/build signals
- Tests should verify generated filenames for representative firmware prefixes and bounded buffers.
- Runtime PNVM load should either complete within timeout or return a clear `-ETIMEDOUT`.
