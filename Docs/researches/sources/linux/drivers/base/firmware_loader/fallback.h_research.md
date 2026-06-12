# Research: sources/linux/drivers/base/firmware_loader/fallback.h

## Purpose
`fallback.h` is the policy-facing interface for optional firmware fallback paths. It exposes the sysfs fallback and platform-firmware fallback entry points while providing compile-time stubs when those features are disabled.

## Important APIs/Data Structures
The key declarations are `firmware_fallback_sysfs()`, `kill_pending_fw_fallback_reqs()`, `fw_fallback_set_cache_timeout()`, `fw_fallback_set_default_timeout()`, and `firmware_fallback_platform()`. The header also pulls in `sysfs.h`, which defines `struct firmware_fallback_config` and `struct fw_sysfs`.

## Control Flow
At compile time, the header chooses between real prototypes and inline stubs. If `CONFIG_FW_LOADER_USER_HELPER` is off, sysfs fallback APIs degrade to no-ops or return the original error. If `CONFIG_EFI_EMBEDDED_FIRMWARE` is off, platform fallback becomes an inline `-ENOENT`.

## Dependencies
It depends on public firmware and device headers plus internal `firmware.h` and `sysfs.h`. The conditional API surface is directly tied to the Kconfig feature matrix.

## Integration Points
`main.c` includes this header to invoke sysfs and platform fallback without scattering `#ifdef` blocks. Other firmware-loader internals use the timeout and abort helpers through this interface.

## Risks
The inline stubs preserve call-site simplicity but can hide feature absence if a reader assumes the fallback logic always exists. Correct interpretation of return values, especially preserving the original direct-load error when sysfs fallback is disabled, matters for caller diagnostics.

## Test/Build Signals
Build output varies with `CONFIG_FW_LOADER_USER_HELPER` and `CONFIG_EFI_EMBEDDED_FIRMWARE`. Runtime signals are indirect: callers either observe real fallback behavior or immediate `-ENOENT`/pass-through behavior from the stubbed paths.
