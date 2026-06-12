# Research: sources/linux/drivers/base/firmware_loader/main.c

## Purpose
`main.c` is the core firmware loader implementation. It handles firmware request APIs, batching and lifetime of private request state, direct filesystem lookup, optional decompression, platform and sysfs fallback, asynchronous request dispatch, and suspend-time firmware caching.

## Important APIs/Data Structures
Core state lives in `struct firmware_cache`, `struct fw_priv`, and optional `struct fw_cache_entry` / `struct fw_name_devm`. Exported APIs include `request_firmware()`, `firmware_request_nowarn()`, `request_firmware_direct()`, `firmware_request_platform()`, `firmware_request_cache()`, `request_firmware_into_buf()`, `request_partial_firmware_into_buf()`, `request_firmware_nowait()`, `firmware_request_nowait_nowarn()`, `release_firmware()`, and internal helpers like `assign_fw()` and `free_fw_priv()`.

## Control Flow
The synchronous request path is `_request_firmware()`. It rejects invalid names containing `..`, consults built-in firmware first, then allocates or reuses a shared `fw_priv` via `_request_firmware_prepare()`. Under kernel credentials it attempts direct filesystem reads from configured paths, optionally retries with `.zst` or `.xz`, optionally tries EFI/platform fallback, and finally invokes sysfs fallback if policy allows. On success `assign_fw()` validates state, optionally records the firmware name in per-device devres for later caching, and hands the data to the caller; on failure it aborts batched peers and releases state. Async requests package those same semantics into `struct firmware_work` and run in workqueue context.

## Dependencies
The file depends on the internal contracts in `firmware.h` and `fallback.h`, built-in firmware helpers, kernel file-reading APIs, security hooks, optional zstd/xz decompression libraries, workqueues, reboot/PM/syscore notification infrastructure, async execution, and devres for cache bookkeeping.

## Integration Points
Almost every firmware consumer in the kernel uses the exported request APIs here. `sysfs.c` and `sysfs_upload.c` share `fw_priv` objects created here. `fallback.c` and `fallback_platform.c` plug into the miss path. `devres.c` participates through firmware-name devres records used by suspend/resume caching. Power management uses the `FW_CACHE` path to pre-cache and later uncache firmware around suspend and hibernation.

## Risks
The file combines many lifetime models: shared batched requests, optional preallocated buffers, vmalloc data, paged buffers, async callbacks, sysfs fallback devices, and PM-time caching. Bugs can easily become use-after-free, double-free, or incomplete wakeups. The direct-load path also depends on security hooks and namespace-aware file reads, so policy changes outside this file can alter behavior significantly.

## Test/Build Signals
Feature coverage depends on `CONFIG_FW_LOADER`, `CONFIG_FW_LOADER_COMPRESS_{XZ,ZSTD}`, `CONFIG_FW_LOADER_USER_HELPER`, `CONFIG_EFI_EMBEDDED_FIRMWARE`, and `CONFIG_FW_CACHE`. Runtime signals include firmware load warnings, debug checksum logs under `FW_LOADER_DEBUG`, successful built-in or compressed-file loads, async callback completion, suspend/resume caching behavior, and proper cleanup during reboot/shutdown via notifier-driven aborts.
